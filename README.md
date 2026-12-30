---

1. What is Ansible?

Ansible is an open-source IT automation tool used for:

- Configuration Management
- Application Deployment
- Infrastructure Provisioning
- Server Management
- Security and Compliance
- Orchestration
- Continuous Delivery

Ansible allows administrators and automation engineers to manage multiple servers from a centralized control node.

Key Features

- Agentless architecture
- Uses SSH for Linux connectivity.
- Uses WinRM or PSRP for Windows connectivity.
- YAML-based playbooks.
- Idempotency.
- Parallel execution.
- Easy integration with REST APIs.
- Supports Linux, Windows, Network Devices, Cloud Platforms.
- Integrates with AWX and Ansible Automation Platform.

---

2. Ansible Architecture

Ansible follows an agentless architecture.

Main Components

1. Control Node
2. Managed Node
3. Inventory
4. Modules
5. Plugins
6. Playbooks
7. Tasks
8. Roles
9. Collections

Control Node

The machine where Ansible is installed and from which automation is executed.

Responsibilities:

- Maintain inventory.
- Execute playbooks.
- Connect to managed nodes.
- Execute modules.
- Manage automation tasks.

Managed Node

The target machine that Ansible manages.

Examples:

- Linux servers
- Windows servers
- Network devices
- Cloud resources

How Ansible Works

1. Ansible reads the inventory file.
2. It identifies the target managed nodes.
3. It establishes a connection using SSH, WinRM or another supported connection plugin.
4. It executes the required module.
5. It collects the execution results.
6. It displays the output.

Architecture Flow

Control Node → Inventory → Connection Plugin → Managed Node → Module Execution → Result

---

3. Installation of Ansible

Install on Ubuntu

sudo apt update
sudo apt install ansible -y

Install using Python PIP

pip install ansible

Verify Installation

ansible --version

Check Ansible Configuration

ansible-config dump

---

4. Ansible Configuration File

The default configuration file is:

/etc/ansible/ansible.cfg

A project can also have its own ansible.cfg.

Important Configuration Parameters

[defaults]

inventory = ./inventory
remote_user = ansible
forks = 5
host_key_checking = False
timeout = 30
roles_path = ./roles

[privilege_escalation]

become = True
become_method = sudo
become_user = root
become_ask_pass = False

Important Parameters

Parameter| Description
inventory| Inventory file location
remote_user| Remote login username
forks| Maximum parallel workers
timeout| Connection timeout
roles_path| Roles directory
become| Enable privilege escalation
host_key_checking| SSH host key verification

Note: The default fork value is 5.

---

5. Inventory in Ansible

Inventory defines the managed nodes that Ansible will automate.

Static Inventory

Example:

[linux]
192.168.1.10
192.168.1.11

[windows]
192.168.1.20
192.168.1.21

[webservers]
192.168.1.30
192.168.1.31

Group Variables

[linux:vars]
ansible_user=ubuntu
ansible_connection=ssh

[windows:vars]
ansible_connection=winrm
ansible_user=Administrator
ansible_winrm_transport=ntlm
ansible_winrm_server_cert_validation=ignore

Nested Groups

[production:children]
linux
windows

Inventory Commands

ansible-inventory --list
ansible-inventory --graph
ansible all --list-hosts
ansible linux --list-hosts

---

6. Ad-hoc Commands

Ad-hoc commands allow us to execute a single task without creating a playbook.

Check Connectivity

ansible all -m ping

Execute Linux Command

ansible linux -m command -a "uptime"

Check Disk Space

ansible linux -m command -a "df -h"

Check Memory

ansible linux -m command -a "free -m"

Install Package

ansible linux -m apt -a "name=nginx state=present" --become

Restart Service

ansible linux -m service -a "name=nginx state=restarted" --become

Windows Example

ansible windows -m ansible.windows.win_ping

---

7. YAML Basics

YAML stands for YAML Ain't Markup Language.

Ansible playbooks are written using YAML.

YAML Rules

- Use spaces instead of tabs.
- Maintain proper indentation.
- Use key-value pairs.
- Use hyphens for list items.
- Use colon to separate keys and values.

Example

name: Prince
role: Automation Engineer
skills:
  - Ansible
  - PowerShell
  - Terraform

Dictionary

server:
  hostname: web01
  os: Linux
  environment: Production

List

servers:
  - web01
  - web02
  - web03

---

8. Ansible Playbooks

A playbook is a YAML file containing one or more plays and tasks.

Basic Playbook

---
- name: Check Linux Server Connectivity
  hosts: linux
  gather_facts: yes

  tasks:
    - name: Check connectivity
      ansible.builtin.ping:

Execute Playbook

ansible-playbook site.yml

Dry Run

ansible-playbook site.yml --check

Syntax Check

ansible-playbook site.yml --syntax-check

Limit Execution to Specific Host

ansible-playbook site.yml --limit web01

Execute Specific Tags

ansible-playbook site.yml --tags install

---

9. Ansible Variables

Variables store reusable values in Ansible.

Defining Variables in Playbook

- name: Variable Example
  hosts: linux

  vars:
    package_name: nginx

  tasks:
    - name: Install package
      ansible.builtin.package:
        name: "{{ package_name }}"
        state: present

Variables in Separate File

vars.yml:

package_name: nginx
service_name: nginx
environment: production

Playbook:

- name: Variable Example
  hosts: linux

  vars_files:
    - vars.yml

  tasks:
    - name: Display package
      ansible.builtin.debug:
        msg: "{{ package_name }}"

Register Variables

Register captures the output of a task.

- name: Check uptime
  hosts: linux

  tasks:
    - name: Get uptime
      ansible.builtin.command: uptime
      register: uptime_output
      changed_when: false

    - name: Display output
      ansible.builtin.debug:
        var: uptime_output.stdout

Facts

Facts are system information automatically collected from managed nodes.

Examples:

- Operating system
- IP address
- Hostname
- Memory
- CPU information

- name: Gather System Facts
  hosts: linux
  gather_facts: yes

  tasks:
    - name: Display hostname
      ansible.builtin.debug:
        var: ansible_hostname

Variable Precedence

Ansible has multiple variable sources and precedence levels.

Common sources include:

1. Role defaults
2. Inventory group variables
3. Inventory host variables
4. Playbook variables
5. Task variables
6. Extra variables (-e)

Extra variables have very high precedence.

---

10. Ansible Loops

Loops execute the same task multiple times using different values.

Basic Loop

- name: Create Users
  hosts: linux

  tasks:
    - name: Create users
      ansible.builtin.user:
        name: "{{ item }}"
        state: present
      loop:
        - user1
        - user2
        - user3

Loop Through Packages

- name: Install Multiple Packages
  hosts: linux

  tasks:
    - name: Install packages
      ansible.builtin.package:
        name: "{{ item }}"
        state: present
      loop:
        - nginx
        - git
        - curl

---

11. Conditional Statements

Conditions allow tasks to execute based on specific requirements.

Using When

- name: OS Based Execution
  hosts: all
  gather_facts: yes

  tasks:
    - name: Display Linux Message
      ansible.builtin.debug:
        msg: "This is Linux Server"
      when: ansible_os_family == "Debian"

Multiple Conditions

when:
  - ansible_os_family == "Debian"
  - ansible_distribution_major_version == "12"

Using If-Else Logic

Ansible uses when, block/rescue/always, and Jinja2 expressions rather than a traditional if-else block.

---

12. Handlers and Notify

Handlers execute only when notified by a task that reports a change.

Example

- name: Configure Nginx
  hosts: linux

  tasks:
    - name: Update configuration
      ansible.builtin.copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: Restart Nginx

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted

Important:

- Handlers run when notified.
- Multiple notifications to the same handler are normally consolidated.
- Handlers generally run at the end of a play.
- Handlers can be flushed using meta: flush_handlers.

---

13. Ansible Roles

Roles provide a reusable and organized structure for automation.

Default Role Structure

roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    ├── vars/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── templates/
    ├── files/
    ├── meta/
    │   └── main.yml
    └── README.md

Create Role

ansible-galaxy role init nginx

Role Tasks

roles/nginx/tasks/main.yml

- name: Install Nginx
  ansible.builtin.package:
    name: nginx
    state: present

- name: Start Nginx
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: yes

Call Role in Playbook

- name: Deploy Web Server
  hosts: linux

  roles:
    - nginx

---

14. Templates in Ansible

Templates allow dynamic configuration file generation using Jinja2.

Example

nginx.conf.j2

server {
    listen {{ nginx_port }};
    server_name {{ ansible_hostname }};
}

Playbook:

- name: Configure Nginx
  hosts: linux

  vars:
    nginx_port: 8080

  tasks:
    - name: Deploy configuration
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/conf.d/default.conf

---

15. Ansible Blocks

Blocks group multiple tasks together.

They are useful for:

- Error handling
- Privilege escalation
- Applying common conditions
- Organizing tasks

Example

- name: Block Example
  hosts: linux

  tasks:
    - name: Application deployment
      block:
        - name: Install application
          ansible.builtin.package:
            name: nginx
            state: present

        - name: Start application
          ansible.builtin.service:
            name: nginx
            state: started

      rescue:
        - name: Handle failure
          ansible.builtin.debug:
            msg: "Deployment failed"

      always:
        - name: Final message
          ansible.builtin.debug:
            msg: "Deployment process completed"

---

16. Error Handling

Important error-handling options:

Option| Purpose
ignore_errors| Continue after a failed task
failed_when| Define custom failure conditions
changed_when| Define custom changed conditions
block| Group tasks
rescue| Execute recovery tasks
always| Execute cleanup tasks
any_errors_fatal| Stop the play across hosts after a fatal failure

Example:

- name: Check Service
  hosts: linux

  tasks:
    - name: Execute command
      ansible.builtin.command: systemctl status nginx
      register: result
      failed_when: result.rc not in [0, 3]
      changed_when: false

---

17. Ansible Facts and Fact Gathering

Facts provide information about managed nodes.

ansible all -m setup

Gather selected facts:

ansible linux -m setup -a "filter=ansible_distribution*"

Disable fact gathering:

gather_facts: no

Use facts for:

- OS-based automation
- Disk monitoring
- Memory reporting
- Server inventory
- Conditional execution

---

18. Ansible Tags

Tags allow selective execution of tasks.

- name: Application Deployment
  hosts: linux

  tasks:
    - name: Install package
      ansible.builtin.package:
        name: nginx
        state: present
      tags:
        - install

    - name: Start service
      ansible.builtin.service:
        name: nginx
        state: started
      tags:
        - service

Commands:

ansible-playbook site.yml --tags install
ansible-playbook site.yml --tags service
ansible-playbook site.yml --skip-tags install

---

19. Ansible Parallelism and Execution Strategy

Ansible supports parallel task execution across managed nodes.

Forks

Forks determine how many worker processes Ansible can use concurrently.

Default value: 5.

[defaults]
forks = 10

Strategies

Linear Strategy

Default strategy. All hosts complete the current task before moving to the next task.

Free Strategy

Hosts can proceed independently without waiting for other hosts to complete the current task.

Example:

- name: Free Strategy Example
  hosts: linux
  strategy: free

  tasks:
    - name: Check uptime
      ansible.builtin.command: uptime

Serial Execution

Serial controls how many hosts are processed in each batch.

- name: Rolling Deployment
  hosts: production
  serial: 5

  tasks:
    - name: Update server
      ansible.builtin.debug:
        msg: "Updating server"

Other important execution concepts:

- throttle
- order
- run_once
- delegate_to
- async
- poll

---

20. Ansible Vault

Ansible Vault encrypts sensitive information.

Create Encrypted File

ansible-vault create secrets.yml

Encrypt Existing File

ansible-vault encrypt secrets.yml

Edit Encrypted File

ansible-vault edit secrets.yml

Run Playbook

ansible-playbook site.yml --ask-vault-pass

Decrypt File

ansible-vault decrypt secrets.yml

Use Vault for:

- Passwords
- API tokens
- Database credentials
- SSH credentials
- Sensitive variables

---

21. Ansible Modules

Modules are units of code that perform specific operations on managed nodes.

Important Linux Modules

Module| Purpose
ping| Connectivity testing
command| Execute commands
shell| Execute shell commands
copy| Copy files
file| Manage files/directories
package| Manage packages
apt| Debian package management
yum/dnf| RPM package management
service| Manage services
user| Manage users
group| Manage groups
template| Deploy Jinja2 templates
lineinfile| Manage individual lines
uri| Interact with HTTP APIs
stat| Check file properties
setup| Gather facts

Important Windows Modules

Module| Purpose
win_ping| Windows connectivity
win_service| Manage Windows services
win_updates| Manage Windows updates
win_copy| Copy files
win_file| Manage files
win_user| Manage users
win_package| Install packages
win_shell| Execute PowerShell
win_command| Execute Windows commands
win_reboot| Reboot Windows

---

22. Ansible Plugins

Plugins extend Ansible functionality.

Types of Plugins

1. Connection Plugins
2. Callback Plugins
3. Inventory Plugins
4. Lookup Plugins
5. Filter Plugins
6. Strategy Plugins
7. Become Plugins
8. Cache Plugins

Examples

- SSH connection plugin
- WinRM connection plugin
- JSON callback plugin
- File lookup plugin
- Password lookup plugin

Modules perform tasks, while plugins extend how Ansible works.

---

23. Ansible Collections

Collections package and distribute Ansible content.

They can contain:

- Modules
- Plugins
- Roles
- Playbooks
- Documentation

Install Collection

ansible-galaxy collection install ansible.windows

List Collections

ansible-galaxy collection list

Example Module

- name: Check Windows Connectivity
  hosts: windows

  tasks:
    - name: Ping Windows
      ansible.windows.win_ping:

---

24. Ansible Galaxy

Ansible Galaxy is a platform for sharing and installing Ansible roles and collections.

Install Role

ansible-galaxy role install geerlingguy.nginx

Install Collection

ansible-galaxy collection install community.general

Create Role

ansible-galaxy role init my_role

---

25. Ansible Windows Automation

Ansible supports Windows automation using WinRM or PSRP.

Inventory Example

[windows]
win01 ansible_host=192.168.1.20

[windows:vars]
ansible_connection=winrm
ansible_user=Administrator
ansible_password="{{ vault_windows_password }}"
ansible_port=5986
ansible_winrm_scheme=https
ansible_winrm_server_cert_validation=ignore

Use Ansible Vault to protect passwords.

Check Windows Connectivity

ansible windows -m ansible.windows.win_ping

Check Windows Service

- name: Check Windows Service
  hosts: windows

  tasks:
    - name: Get VSS service status
      ansible.windows.win_service_info:
        name: VSS
      register: vss_status

    - name: Display status
      ansible.builtin.debug:
        var: vss_status

Restart Windows Service

- name: Restart VSS Service
  hosts: windows

  tasks:
    - name: Restart VSS
      ansible.windows.win_service:
        name: VSS
        state: restarted

---

26. Ansible REST API Integration

Ansible can communicate with external applications using REST APIs.

The URI module is used for HTTP and HTTPS requests.

Important HTTP Methods

Method| Purpose
GET| Retrieve information
POST| Create information
PUT| Update or replace information
PATCH| Partially update information
DELETE| Delete information

Example: REST API GET Request

- name: REST API Example
  hosts: localhost
  connection: local

  tasks:
    - name: Get API Response
      ansible.builtin.uri:
        url: https://example.com/api/servers
        method: GET
        return_content: yes
        status_code: 200
      register: api_response

    - name: Display response
      ansible.builtin.debug:
        var: api_response.json

Example: REST API POST Request

- name: Create Incident
  hosts: localhost
  connection: local

  tasks:
    - name: Create ServiceNow Incident
      ansible.builtin.uri:
        url: "{{ servicenow_url }}/api/now/table/incident"
        method: POST
        headers:
          Authorization: "Bearer {{ access_token }}"
          Content-Type: "application/json"
          Accept: "application/json"
        body_format: json
        body:
          short_description: "VSS Service is stopped"
          urgency: "2"
        status_code: 201
        return_content: yes
      register: incident_result

Never hardcode API tokens. Store them securely using Ansible Vault or a secrets manager.

---

27. AWX – Ansible Automation Platform

AWX is an open-source web-based automation platform for managing and executing Ansible automation.

Important AWX Components

1. Organizations
2. Users
3. Teams
4. Credentials
5. Projects
6. Inventories
7. Hosts
8. Groups
9. Job Templates
10. Workflow Templates
11. Schedules
12. Notifications
13. Execution Environments

AWX Workflow

1. Create an organization.
2. Configure credentials.
3. Create a project.
4. Connect Git repository.
5. Create an inventory.
6. Add hosts and groups.
7. Create a job template.
8. Select the project and playbook.
9. Launch the job.
10. Monitor job output and results.

Job Template

A Job Template defines how an Ansible playbook should execute.

It contains:

- Inventory
- Project
- Playbook
- Credentials
- Execution Environment
- Variables
- Tags
- Limits

AWX REST API

AWX provides REST APIs to automate operations such as:

- Launching job templates.
- Checking job status.
- Retrieving job output.
- Managing inventories.
- Managing credentials.
- Updating projects.
- Managing schedules.

Example:

curl -X GET \
  https://awx.example.com/api/v2/job_templates/ \
  -H "Authorization: Bearer <TOKEN>"

---

28. Real-World Enterprise Automation Use Cases

Use Case 1: Windows Service Restart Automation

Requirement:

When a ServiceNow incident is generated for a stopped Windows service, Ansible should restart the service automatically.

Workflow:

1. ServiceNow incident is created.
2. AWX periodically polls ServiceNow API.
3. AWX identifies matching incidents.
4. AWX launches the appropriate job template.
5. Ansible connects to the target Windows server.
6. Ansible checks the service status.
7. Ansible restarts the service if required.
8. Ansible verifies the service status.
9. AWX returns the execution result.
10. ServiceNow incident is updated.

Use Case 2: Windows Patching

1. Retrieve server list.
2. Validate server availability.
3. Check available updates.
4. Install approved patches.
5. Reboot when required.
6. Verify server connectivity.
7. Generate patching report.

Use Case 3: Linux Disk Space Monitoring

1. Collect disk information.
2. Identify partitions exceeding threshold.
3. Execute cleanup tasks if approved.
4. Verify available disk space.
5. Generate report.

Use Case 4: User Management

- Create users.
- Delete users.
- Modify user permissions.
- Add users to groups.
- Manage SSH access.

Use Case 5: Application Deployment

- Install application packages.
- Deploy configuration files.
- Restart services.
- Validate application health.

---

29. Ansible Best Practices

1. Use roles for reusable automation.
2. Store sensitive information in Ansible Vault.
3. Use meaningful variable names.
4. Maintain proper directory structure.
5. Use FQCN (Fully Qualified Collection Names).
6. Implement error handling.
7. Use handlers for service restarts.
8. Use check mode where supported.
9. Test playbooks in non-production environments.
10. Maintain code in Git.
11. Use CI/CD pipelines.
12. Use separate inventories for development, testing, and production.
13. Avoid hardcoded credentials.
14. Implement logging and monitoring.
15. Use serial execution for controlled production changes.
16. Validate results after every critical operation.

---

30. Important Ansible Commands Cheat Sheet

Command| Description
ansible --version| Check Ansible version
ansible all -m ping| Test connectivity
ansible-inventory --list| Display inventory
ansible-inventory --graph| Display inventory groups
ansible-playbook site.yml| Execute playbook
ansible-playbook site.yml --check| Dry run
ansible-playbook site.yml --syntax-check| Validate syntax
ansible-playbook site.yml -vvv| Detailed execution output
ansible-playbook site.yml --limit web01| Run on specific host
ansible-doc copy| Module documentation
ansible-config dump| Display configuration
ansible-galaxy collection list| List collections
ansible-vault create secrets.yml| Create encrypted file

---

31. Recommended Project Directory Structure

ansible-project/
│
├── ansible.cfg
├── inventory/
│   ├── development
│   ├── testing
│   └── production
│
├── group_vars/
│   ├── all.yml
│   ├── linux.yml
│   └── windows.yml
│
├── host_vars/
│
├── playbooks/
│   ├── site.yml
│   ├── linux.yml
│   ├── windows.yml
│   ├── patching.yml
│   └── service_restart.yml
│
├── roles/
│   ├── nginx/
│   ├── windows_service/
│   └── patch_management/
│
├── templates/
├── files/
├── vars/
├── handlers/
├── collections/
├── requirements.yml
├── README.md
└── .gitignore

---

32. Ansible Learning Roadmap

Beginner Level

- Ansible introduction
- Architecture
- Installation
- Configuration
- Inventory
- Ad-hoc commands
- YAML basics
- Playbooks

Intermediate Level

- Variables
- Facts
- Loops
- Conditions
- Handlers
- Roles
- Templates
- Tags
- Ansible Vault
- Error handling

Advanced Level

- Strategy plugins
- Parallel execution
- Async and polling
- Delegation
- Dynamic inventory
- Custom plugins
- Collections
- REST API integration
- AWX
- CI/CD integration
- Enterprise automation

---

33. Practical Hands-on Projects

No.| Project| Level
1| Linux connectivity check| Beginner
2| Install multiple packages| Beginner
3| Create Linux users| Beginner
4| Manage Linux services| Beginner
5| Windows service management| Intermediate
6| Windows patch automation| Intermediate
7| Dynamic inventory| Intermediate
8| Create reusable Ansible roles| Intermediate
9| REST API integration| Advanced
10| ServiceNow incident remediation| Advanced
11| AWX job template automation| Advanced
12| End-to-end enterprise automation| Advanced

---

34. Useful Official Documentation

- Ansible Documentation: https://docs.ansible.com/
- Ansible Playbooks: https://docs.ansible.com/ansible/latest/playbook_guide/
- Ansible Modules: https://docs.ansible.com/ansible/latest/collections/index_module.html
- Ansible Galaxy: https://galaxy.ansible.com/
- Ansible Vault: https://docs.ansible.com/ansible/latest/vault_guide/
- AWX Documentation: https://ansible.readthedocs.io/projects/awx/en/latest/

---

Conclusion

Ansible is a powerful automation tool that simplifies infrastructure management, configuration management, application deployment, and enterprise IT operations.

Understanding Ansible fundamentals, playbooks, roles, variables, modules, REST API integration, and AWX is essential for becoming a professional Automation Engineer.

Keep Learning. Keep Automating.