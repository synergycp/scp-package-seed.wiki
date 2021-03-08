Welcome to the SynergyCP Package Development wiki!

## Installation
First, you will need to install the developer version of SynergyCP. **Do not use the developer version of SynergyCP on a production machine** as it has developer tools that create security risks.

 1. Install the SynergyCP Docker swarm (you must run this as a user with sudo access). This must be done on an Ubuntu or Debian OS - we recommend doing this in a [Virtual Machine](https://www.howtogeek.com/117635/how-to-install-kvm-and-create-virtual-machines-on-ubuntu/) as the server will boot when your OS boots and there's no easy way to uninstall it all later. Warning: this is a very large application and can end up taking 20+GB of space due to all of the operating system files. You may delete those OS files from the system after the installation if you do not plan on testing OS reloads from your development server. They are located in `/scp/pxe/file/srv/`.
    
    ```bash
    cd /tmp && wget https://install.synergycp.com/bm/app-dev.sh && bash app-dev.sh
    ```
    
 2. For convenience, it is recommended that you setup non-root access to docker using the instructions [here](http://askubuntu.com/questions/477551/how-can-i-use-docker-without-sudo).
 3. Add
    
    ```
    127.0.0.1 dev.synergycp.com admin.dev.synergycp.com api.dev.synergycp.com 
    ```
    
    to `/etc/hosts`. If you are running docker in a virtual machine or remote server, you should do this on your development machine and replace `127.0.0.1` with the IP of your VM/server.
  4. You'll probably want to start by [Seeding the application with development data](Seeding-the-Application-with-default-data)
  5. You'll want to familiarize yourself with the [developer environment URLs](Developer-Environment-(Database-UI,-etc.))

## Package Architecture
SynergyCP Packages are like small [Laravel](https://laravel.com/docs/5.3/) applications. The default folder structure will be very familiar for anyone who has used Laravel, but you are free to modify it. Packages can register their own [Routes](https://laravel.com/docs/5.2/routing), [Service Providers](https://laravel.com/docs/5.2/providers), and can use [Database Migrations](https://laravel.com/docs/5.2/migrations).

Please read through the links on the sidebar (to the right) for further information.