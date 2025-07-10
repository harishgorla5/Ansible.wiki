Handlers, Templates (Jinja2), Loops, and Roles

---

## 📘 1. What are Handlers?

Handlers are special tasks that **only run when notified**. They are useful for actions like restarting services after config changes.

### 🔹 Example with Handler

```yaml
- name: Install and configure Apache
  hosts: web
  become: true
  tasks:
    - name: Install Apache
      yum:
        name: httpd
        state: present

    - name: Copy homepage
      copy:
        src: index.html
        dest: /var/www/html/index.html
      notify: Restart Apache

  handlers:
    - name: Restart Apache
      service:
        name: httpd
        state: restarted
```

---

## 📘 2. Templates with Jinja2

Templates allow you to create dynamic configuration files using variables.

### 🔹 Template Example: `index.j2`

```html
<h1>Welcome to {{ ansible_hostname }}</h1>
```

### 🔹 Playbook Example

```yaml
- name: Deploy dynamic homepage
  hosts: web
  become: true
  tasks:
    - name: Deploy template
      template:
        src: index.j2
        dest: /var/www/html/index.html
```

---

## 🔁 3. Loops

Ansible supports loops to perform tasks repeatedly.

### 🔹 Example: Create multiple users

```yaml
- name: Add multiple users
  hosts: all
  become: true
  tasks:
    - name: Create users
      user:
        name: "{{ item }}"
        state: present
      loop:
        - user1
        - user2
        - user3
```

---

## 📦 4. Roles (Reusable Playbooks)

Roles are self-contained sets of tasks, variables, files, templates, and handlers organized in a standard structure.

### 🔹 Create a Role
```bash
ansible-galaxy init apache
```

### 🔹 Directory Structure:
```
apache/
├── defaults
│   └── main.yml
├── files
├── handlers
│   └── main.yml
├── tasks
│   └── main.yml
├── templates
├── vars
│   └── main.yml
```

### 🔹 Use Role in Playbook

```yaml
- name: Apply Apache role
  hosts: web
  become: true
  roles:
    - apache
```

---

## 🧪 Real-World Lab

> 🔧 Goal: Use a role to install and configure Apache, using a Jinja2 template for homepage and handlers to restart the service.

### 1. Create role
```bash
ansible-galaxy init apache
```

### 2. `apache/tasks/main.yml`
```yaml
- name: Install Apache
  yum:
    name: httpd
    state: present

- name: Deploy homepage
  template:
    src: index.j2
    dest: /var/www/html/index.html
  notify: Restart Apache
```

### 3. `apache/handlers/main.yml`
```yaml
- name: Restart Apache
  service:
    name: httpd
    state: restarted
```

### 4. `apache/templates/index.j2`
```html
<h1>Hello from {{ inventory_hostname }}</h1>
```

### 5. Playbook to call role: `site.yml`
```yaml
- name: Web Server Setup using Role
  hosts: web
  become: true
  roles:
    - apache
```

### 6. Run:
```bash
ansible-playbook -i inventory site.yml
```

---

## 🧠 Homework

1. Create a role `mariadb` to install and configure MariaDB
2. Use a Jinja2 template to configure `/etc/my.cnf`
3. Use handlers to restart the MariaDB service if the config changes

---

## ✅ Summary

| Topic | Covered |
|-------|---------|
| Handlers | ✅ |
| Jinja2 Templates | ✅ |
| Loops | ✅ |
| Roles | ✅ |
| Practical Role-based Playbook | ✅ |

---