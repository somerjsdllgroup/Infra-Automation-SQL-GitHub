# Infra-Automation-SQL & Tower-SQL Copilot Instructions

## Repository Overview

This is a SQL Server infrastructure automation monorepo with two primary components:

1. **Infra-Automation-SQL** (`/DBAInventory`, `/DBAUtility`, `SQL.*` folders): SQL Server database schemas, scripts, and deployment pipelines (Azure DevOps)
2. **Infra-Automation-Tower-SQL** (Ansible): Tower/AWX automation playbooks for Windows-based SQL Server operations (DB refresh, DSC configuration, permissions, reports)

Both repos automate DBA tasks across IADEV (development) and DTAP (production) environments, integrated with **Cohesity** backup systems and **ServiceNow** request workflows.

## Architecture & Data Flow

### Control Flow (Tower-SQL)
- **Entry**: Top-level playbooks (e.g., `run_sql_db_refresh.yml`) run on `localhost`
- **Add host**: Uses `add_host` to register `sql_management_server` (Windows VM) as `target_hosts`
- **Execution**: Imports role-specific tasks (e.g., `sql_db_refresh`, `permissions`) to `target_hosts` via WinRM (HTTPS Kerberos)
- **Cleanup**: Always block removes temporary script directories created at `tempdir_register.path`

### Data Sources (ServiceNow → Ansible)
Variables prefixed `form_*` come from ServiceNow forms:
- `form_role`, `form_role_action`: which playbook/task to run
- `form_restore_date`, `form_date_option`: backup recovery point selection
- `form_source_db_*`, `form_target_db_*`: source/target database identity
- `form_linkedapplication`: requestor CI for audit trails

### Integration Points
- **Cohesity**: `Get-RecoveryPoint.ps1` and restore scripts query backup recovery points; credentials in vault
- **ServiceNow**: Forms feed variables via `ansible-playbook -e` (Tower orchestration)
- **Active Directory**: Delegation groups (`ad_sa_group_dev`, `ad_sa_group_prd`) for privilege escalation

## Key Conventions & Patterns

### Ansible Role Structure
All roles follow the same pattern:
1. **Copy scripts** from `group_vars/all/scripts/<role>/` to `{{ tempdir_register.path }}` on target host
2. **Execute PowerShell** via `win_shell`, invoking copied scripts with `Join-Path` (never hardcode host paths)
3. **Register output** to `*_rv` variables (e.g., `recovery_point_rv`)
4. **Assert/Parse** stdout using `regex_findall` and `set_fact` to extract values
5. **Cleanup always** in `always:` block to remove temp directory

Example task (from `roles/sql_db_refresh/tasks/main.yaml`):
```yaml
- name: Get recovery point
  win_shell: |
    . $(Join-Path -Path {{ tempdir_register.path }} -ChildPath 'Get-RecoveryPoint.ps1')
    Get-RecoveryPoint -RestoreDate {{ form_restore_date }} ...
  become: yes
  become_method: runas
  become_user: "{{ ansible_user }}"
  register: recovery_point_rv
  no_log: true
```

### Variable Naming Conventions
- `*_rv` suffix: registered result from `win_shell` (contains `.stdout`, `.stdout_lines`, `.rc`)
- `*_path`: file system paths (templates expand with `{{ }}`)
- `db_*`, `*_server`, `*_instance`: database/host identifiers
- `form_*`: incoming ServiceNow parameters (should not be modified)

### Error Handling
- Use `no_log: true` on tasks handling credentials (passwords, connection strings)
- Use `ansible.builtin.assert` to validate critical script outputs before proceeding
- Use `failed_when` on `set_fact` to fail tasks if parsing critical values returns empty
- Use `ignore_errors: true` sparingly; prefer explicit error handling with `assert` + `fail`

## SQL Server Projects (DBAInventory, DBAUtility)

Both are **SQL Server Data Tools (SSDT)** projects (`.sqlproj`):
- Define schemas, tables, views, functions, stored procedures under `dbo/`, `Security/`, etc.
- Build outputs `.dacpac` files; deploy via Azure DevOps pipelines
- Located in: `/DBAInventory` (configuration/metadata), `/DBAUtility` (helper functions, logging)

### Deployment Pipelines
Each `SQL.*` folder has `azure-pipelines.yml`:
- **Trigger**: None (scheduled via `schedules:` cron or manual)
- **Branch strategy**: `master` = DTAP (prod), `dev` = IADEV (dev); uses conditional stages
- **Shared templates**: References `Infra-Automation-Generic` shared repo for common tasks
- **UTC time**: All cron schedules in UTC (CET -2)

## Developer Workflows

### Run DB Refresh Playbook (locally):
```bash
ansible-playbook -i inventory/inventory run_sql_db_refresh.yml \
  -e "form_role=dbrefresh form_role_action=refresh \
      form_restore_date='2025-12-01' form_source_db_name=MyDB \
      form_target_db_name=MyDB_DEV"
```

### Add a New Task to a Role:
1. Place PowerShell script in `group_vars/all/scripts/<role>/`
2. Create task in `roles/<role>/tasks/main.yaml` following the copy→execute→register→assert pattern
3. Use `become: yes` + `become_method: runis` for elevated operations
4. Mark sensitive data with `no_log: true`

### Debug Script Output:
```yaml
- name: Debug recovery point
  debug:
    msg: "{{ recovery_point_rv.stdout_lines }}"
```

## Files to Reference for Examples

- **Playbooks**: `run_sql_db_refresh.yml`, `run_sql_dsc.yml`, `run_sql_permissions.yml`
- **Roles**: `roles/sql_db_refresh/`, `roles/permissions/` (cleanest pattern implementations)
- **Inventory**: `group_vars/all/vars.yaml` (central vars, environment conditionals)
- **Scripts**: `group_vars/all/scripts/SQL.DBRefresh/`, `group_vars/all/scripts/SQLServerDsc/`
- **SQL projects**: `DBAInventory/dbo/`, `DBAUtility/dbo/` (schema definitions)

## What Copilot Should Do First

When editing this codebase:
1. **Identify environment** (IADEV or DTAP) from variables and branch names
2. **Respect Windows targets**: Always use `win_*` modules; never convert to posix shell
3. **Preserve role pattern**: Copy→Execute→Register→Assert. Do not diverge for convenience
4. **Protect secrets**: Mark all tasks with credentials/passwords as `no_log: true`
5. **Use existing regex patterns**: Study existing `regex_findall()` calls in similar tasks
6. **Test locally**: Run playbooks with `-e` overrides on localhost before committing
7. **Check branch conditionals**: If editing pipelines, verify `master` vs. `dev` stage logic

---

*Last updated: 2026-02-16 | Multi-repo coordination required for changes spanning SQL projects & Tower automation*
