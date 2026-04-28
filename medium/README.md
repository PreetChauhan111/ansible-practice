MEDIUM (1/10)

Create a playbook that:

Installs nginx
Starts the service
Creates /var/www/html/index.html with content "Welcome to Ansible"
Uses handlers to restart nginx only if the file changes

MEDIUM (2/10)

Create a playbook that:

Creates a group developers
Creates users alice, bob
Adds both users to developers group

MEDIUM (3/10)

Create a playbook that:

Installs httpd (RedHat) or apache2 (Debian)
Starts and enables the service
Uses vars to define package and service name instead of hardcoding

MEDIUM (4/10)

Create a playbook that:

Copies a template file (index.j2) to /var/www/html/index.html
The template should include a variable env
Pass env=production from playbook
Restart service using handler if template changes

MEDIUM (5/10)

Create a playbook that:

Runs a command uptime
Registers the output
Prints the output using debug

MEDIUM (6/10)

Create a playbook that:

Installs nginx
Opens port 80 using:
ufw for Debian
firewalld for RedHat
Uses condition based on OS family

MEDIUM (7/10)

Create a playbook that:

Creates a file /tmp/config.txt
Adds multiple lines:
ENV=prod
DEBUG=false
Ensure both lines exist (idempotent, no duplicates)

MEDIUM (8/10)

Create a playbook that:

Installs nginx
Creates a handler
Handler should reload (not restart) nginx
Trigger handler only when config file /etc/nginx/nginx.conf changes

MEDIUM (9/10)

Create a playbook that:

Installs nginx
Uses a loop to create multiple files:
/var/www/html/app1.html
/var/www/html/app2.html
Each file should contain its own name as content (dynamic using loop)

MEDIUM (10/10)

Create a playbook that:

Uses tags
One task tagged install
One task tagged config
One task tagged service
Demonstrate proper tag usage structure