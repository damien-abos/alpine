# Alpine Linux Repository

This repository contains custom packages for Alpine Linux, organized by architecture.

## Repository Installation

1. **Download the public key**  
   Add the public key to your system to verify the authenticity of the packages:

   ```sh
   wget https://damien-abos.github.io/alpine/damien.abos@gmail.com-68910a2a.rsa.pub
   sudo mv damien.abos@gmail.com-68910a2a.rsa.pub /etc/apk/keys/
   ```

2. **Add the repository to `/etc/apk/repositories`**  
   Add the following line:

   ```
   https://damien-abos.github.io/alpine/testing
   ```


3. **Update the index**  
   ```sh
   sudo apk update
   ```

## Available Packages

- `glpi` : Main GLPI application (IT asset management and helpdesk)
- `glpi-apache2` : Apache2 integration for GLPI (web server configuration)
- `glpi-doc` : Documentation files for GLPI
- `glpi-fpm` : PHP-FPM integration for GLPI (FastCGI Process Manager)
- `glpi-nginx` : Nginx integration for GLPI (web server configuration)

## See Also

- [Repositories - Alpine Linux](https://wiki.alpinelinux.org/wiki/Repositories)
- [Damien Abos / aports (testing/glpi)](https://gitlab.alpinelinux.org/damien-abos/aports/-/tree/testing/glpi?ref_type=heads)

## Support

For any questions, [https://github.com/damien-abos/alpine/issues](https://github.com/damien-abos/alpine/issues)
