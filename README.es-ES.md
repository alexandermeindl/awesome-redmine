

# Awesome Redmine [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Run Awesomebot](https://github.com/alexandermeindl/awesome-redmine/actions/workflows/awesomebot.yml/badge.svg)](https://github.com/alexandermeindl/awesome-redmine/actions/workflows/awesomebot.yml) [![Run Markdownlint](https://github.com/alexandermeindl/awesome-redmine/actions/workflows/markdownlint.yml/badge.svg)](https://github.com/alexandermeindl/awesome-redmine/actions/workflows/markdownlint.yml)

[Redmine](https://www.redmine.org/) es una aplicación web flexible de gestión de proyectos. Escrita usando el framework Ruby on Rails, es multiplataforma y compatible con múltiples bases de datos.

Redmine es de código abierto y se distribuye bajo los términos de la [Licencia Pública General de GNU v2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html) (GPL).

>Una lista curada de fantásticos recursos, plugins, temas y servicios de Redmine.

## Contenido

- [Awesome Redmine ![Awesome](https://awesome.re)](#awesome-redmine-)
  - [Contenido](#contents)
  - [Recursos oficiales](#official-resources)
  - [Plugins](#plugins)
    - [Plugins activos](#active-plugins)
    - [Plugins inactivos](#inactive-plugins)
    - [Plugins comerciales](#commercial-plugins)
  - [Temas](#themes)
    - [Temas activos](#active-themes)
    - [Temas inactivos](#inactive-themes)
    - [Temas comerciales](#commercial-themes)
  - [Gemas de Redmine](#redmine-gems)
  - [Envoltorios de API](#api-wrapper)
  - [Alojamiento](#hosting)
  - [Servicios web basados en Redmine](#redmine-based-web-services)
  - [Libros](#books)
  - [Otros canales](#other-channels)
  - [Integraciones de Redmine de terceros](#third-party-redmine-integrations)
  - [Contribuir](#contributing)

## Recursos oficiales

- [redmine.org](https://www.redmine.org/) - Página web oficial de Redmine
- [Descarga](https://www.redmine.org/projects/redmine/wiki/Download)
- [Git](https://github.com/redmine/redmine)
- [Directorio de plugins](https://www.redmine.org/plugins?page=1&sort=rating)
- [API de Redmine](https://www.redmine.org/projects/redmine/wiki/rest_api)

## Plugins

_Encuentra más plugins de Redmine en GitHub con la etiqueta [redmine-plugin](https://github.com/topics/redmine-plugin)_

### Plugins activos

_Plugins que son compatibles con la última versión estable de Redmine 5 y están en desarrollo activo._

- [additionals](https://github.com/alphanodes/additionals) - Plugin de Redmine para personalizar fácilmente la configuración, el texto y la visualización de contenido mediante paneles personalizados o basados en roles (arrastrar y soltar), proporcionando macros de wiki y funcionando como biblioteca para otros plugins.
- [additional_tags](https://github.com/AlphaNodes/additional_tags) - Añade funcionalidad de etiquetas a incidencias y páginas de wiki, así como a entidades de plugins compatibles.
- [issue_recurring](https://github.com/cryptogopher/issue_recurring) - Plugin para Redmine que permite programar la recurrencia de incidencias según un calendario.
- [kanban](https://github.com/happy-se-life/kanban) - Plugin Kanban para Redmine.
- [mega_calendar](https://github.com/berti92/mega_calendar) - Ofrece un mejor calendario y más opciones para mostrar incidencias y festivos.
- [redmica_ui_extension](https://github.com/redmica/redmica_ui_extension) - Este plugin añade mejoras útiles de interfaz de usuario difíciles de implementar en Redmine directamente.
- [redmine_banner](https://github.com/agileware-jp/redmine_banner) - Plugin para Redmine que muestra un mensaje de banner a nivel del sitio.
- [redmine_custom_workflows](https://github.com/anteo/redmine_custom_workflows) - Permite crear flujos de trabajo personalizados para Redmine.
- [redmine_collapsible_sidebar](https://github.com/AlphaNodes/redmine_collapsible_sidebar) -  Permite una barra lateral colapsable. Usa almacenamiento local para recordar el estado de la barra lateral en cada página
- [redmine_dark](https://github.com/fraoustin/redmine_dark) - Añade tema oscuro para Redmine (como plugin).
- [redmine_dashboard](https://github.com/jgraichen/redmine_dashboard) - Este plugin añade un panel de incidencias que soporta arrastrar y soltar, así como diversos filtros y agrupaciones.
- [redmine_dmsf](https://github.com/danmunn/redmine_dmsf) - Redmine DMSF es un plugin de características de sistema de gestión documental para el sistema de seguimiento de incidencias de Redmine; está diseñado para reemplazar el módulo de Documentos actual de Redmine.
- [redmine_drawio](https://www.redmine.org/plugins/redmine_drawio) - Plugin de macros para incrustar diagramas draw.io en páginas wiki de Redmine.
- [redmine_env_auth](https://github.com/Intera/redmine_env_auth) - Plugin de autenticación por entorno para Redmine.
- [redmine_extended_watchers](https://github.com/maxrossello/redmine_extended_watchers) - Otorga permisos adicionales de visualización de incidencias y proyectos a los usuarios observadores.
- [redmine_git_hosting](https://github.com/redmine-git-hosting/redmine_git_hosting) - Un plugin para Redmine que facilita la configuración de tu propio alojamiento Git.
- [redmine_github_hook](https://github.com/koppen/redmine_github_hook) - Permite que tu instalación de Redmine sea notificada cuando se realicen cambios en un repositorio de Github.
- [redmine_hedgedoc](https://github.com/AlphaNodes/redmine_hedgedoc) - Integración con HedgeDoc.
- [redmine_helpdesk](https://github.com/jfqd/redmine_helpdesk) - Plugin de helpdesk ligero para Redmine.
- [redmine_indicator](https://github.com/fraoustin/redmine_indicator) - Añade un bloque con indicadores principales en la página personal y en la página del proyecto.
- [redmine_issue_evm](https://github.com/momibun926/redmine_issue_evm) - Este plugin proporciona la función de calcular el valor ganado (EVM) de los proyectos.
- [redmine_issues_panel](https://github.com/redmica/redmine_issues_panel) - Este es un plugin para Redmine que muestra las incidencias por estado y permite cambiar su estado mediante arrastrar y soltar.
- [redmine_issues_tree](https://github.com/Loriowar/redmine_issues_tree) - Proporciona una vista en árbol de la lista de incidencias de Redmine.
- [redmine_issue_view_columns](https://github.com/AlphaNodes/redmine_issue_view_columns) - Plugin de Redmine para personalizar las columnas mostradas en subtareas e incidencias relacionadas en la página de incidencias.
- [redmine_issue_template](https://github.com/agileware-jp/redmine_issue_templates) - Plantilla de incidencias para Redmine.
- [redmine_lightbox](https://github.com/AlphaNodes/redmine_lightbox) - Lightbox para archivos adjuntos de imagen en Redmine
- [redmine_messenger](https://github.com/AlphaNodes/redmine_messenger) - Plugin de mensajería para Redmine con soporte para Slack, Discord, Rocket.Chat y Mattermost.
- [redmine_privacy_terms](https://github.com/alphanodes/redmine_privacy_terms) - Plugin de Redmine para añadir información de cookies de privacidad y términos para usuarios en Redmine.
- [redmine_ref_issues](https://github.com/alphanodes/redmine_ref_issues) - Macro wiki de Redmine para listar incidencias.
- [redmine_saml](https://github.com/AlphaNodes/redmine_saml) - Plugin de Redmine que añade autenticación SAML a Redmine.
- [redmine_sudo](https://github.com/alphanodes/redmine_sudo) - Sudo para Redmine: trabaja sin permisos de administrador y conmuta a ellos cuando sea necesario.
- [redmine_theme_changer](https://github.com/haru/redmine_theme_changer) - Este plugin para Redmine permite a cada usuario seleccionar el tema de Redmine desde el menú de cuenta.
- [redmine_wktime](https://github.com/dhanasingh/redmine_wktime) - ERPmine es un ERP gratuito y de código abierto para la industria de servicios.
- [redmine_wysiwyg_editor](https://github.com/taqueci/redmine_wysiwyg_editor) - Plugin de editor WYSIWYG para Redmine.
- [redmine_xlsx_format_issue_exporter](https://github.com/two-pack/redmine_xlsx_format_issue_exporter) - Plugin de Redmine que exporta la lista de incidencias a un archivo en formato XLSX.
- [sidebar_hide](https://github.com/AlphaNodes/sidebar_hide) - Añade un botón sencillo para ocultar la barra lateral de Redmine.
- [scrum](https://redmine.ociotec.com/projects/redmine-plugin-scrum) - Plugin para gestionar proyectos Scrum con Redmine.
- [view_customize](https://github.com/onozaty/redmine-view-customize) - Plugin de personalización de vistas para Redmine.

### Plugins inactivos

_Plugins que no son compatibles con la última versión estable de Redmine o que no han sido actualizados en el último año._

- [redmine_ldap_sync](https://github.com/tainewoo/redmine_ldap_sync) - Un plugin de Redmine para sincronizar tanto usuarios como grupos con un servidor LDAP.
- [redmine_knowledgebase](https://github.com/alexbevi/redmine_knowledgebase) - Un plugin de base de conocimientos para Redmine.
- [redmine_workload](https://github.com/xmera-circle/redmine_workload) - Calcula la carga de trabajo de los usuarios a lo largo del tiempo.

### Plugins comerciales

_Plugins proporcionados por empresas y que no se pueden descargar sin una licencia, sin iniciar sesión o sin proporcionar una dirección de correo electrónico. Plugins sin repositorio de código público._

- [redmine_agile](https://www.redmineup.com/pages/plugins/agile) - Tableros Scrum y Kanban editables con arrastrar y soltar, y gráficos Ágiles.
- [redmine_automation](https://alphanodes.com/redmine-automation) - Usa reglas y programaciones de tiempo para automatizar tareas rutinarias y optimizar volúmenes de datos existentes.
- [redmine_checklists](https://www.redmineup.com/pages/plugins/checklists) - Listas de verificación simples pero potentes para incidencias.
- [redmine_contacts](https://www.redmineup.com/pages/plugins/crm) - Gestión de contactos, cuentas y negociaciones dentro de proyectos.
- [redmine_contacts_helpdesk](https://www.redmineup.com/pages/plugins/helpdesk) - Gestión de tickets de soporte dentro de las incidencias.
- [redmine_db](https://alphanodes.com/redmine-db) - Alternativa a listados de Excel para mantenerse al día con información relevante del proyecto almacenada en Redmine, como información técnica y contratos
- [redmine_devops](https://alphanodes.com/redmine-devops) - Conexión de herramientas DevOps a Redmine (compatible con GitLab, GitHub, Jenkins, Zabbix y sistemas de Redmine de terceros).
- [redmine_drive](https://www.redmineup.com/pages/plugins/drive) - Almacenamiento de archivos en la nube con funciones de compartición para clientes y empleados sin autorización.
- [redmine_hrm](https://alphanodes.com/redmine-hrm) - Planificación de recursos y gestión de asistencia para equipos de proyectos flexibles o ágiles.
- [redmine_outlook](https://www.redmine.org/plugins/redmine-outlook-addin) - Esta extensión está profundamente integrada con Microsoft Outlook, lo que permite sincronizar incidencias, proyectos, contactos y calendario, además de acceder rápidamente a archivos adjuntos y mensajes en tu cuenta de Redmine.
- [redmine_passwords](https://alphanodes.com/redmine-passwords) - Herramienta centralizada de gestión de contraseñas para administrar y compartir datos sensibles dentro de equipos de proyectos.
- [redmine_questions](https://www.redmineup.com/pages/plugins/questions) - Crea páginas de FAQ, Q&A, bases de conocimientos e informes de ideas.
- [redmine_reporting](https://alphanodes.com/redmine-reporting) - Información ampliada para tomadores de decisiones, interesados o directores de proyecto para supervisar métricas relevantes del proyecto como SLA de incidencias, presupuesto, hitos, etc.
- [redmine_resources](https://www.redmineup.com/pages/plugins/resources) - Gestión de asignación de recursos para Redmine.
- [redmine_wiki_guide](https://alphanodes.com/redmine-wiki-guide) - Convierte tu Wiki de Redmine en un portal de autoservicio perfecto.

## Temas

### Temas activos

_Temas compatibles con la última versión estable de Redmine 5 y en desarrollo activo._

- [Bleuclair](https://github.com/farend/redmine_theme_farend_bleuclair) - Tema Bleuclair de farend
- [redmine-theme-minimalflat2](https://github.com/akabekobeko/redmine-theme-minimalflat2) - Tema minimalista y plano para Redmine.

### Temas inactivos

_Temas compatibles con versiones antiguas de Redmine o que no están en desarrollo activo._

- [flatly_light_redmine](https://github.com/Nitrino/flatly_light_redmine) - Tema ligero Flatly para Redmine.
- [PurpleMine2](https://github.com/mrliptontea/PurpleMine2) - Un tema gratuito de Redmine para navegadores modernos.
- [redmine-theme-gitmike](https://github.com/makotokw/redmine-theme-gitmike) - Un tema estilo GitHub para Redmine.

### Temas comerciales

_Temas proporcionados por empresas y que no se pueden descargar sin una licencia, sin iniciar sesión o sin proporcionar una dirección de correo electrónico. Temas sin repositorio de código público._

- [Abacusmine](https://www.abacusthemes.com/) - Tema adaptable para las últimas versiones de Redmine.
- [Boostmine](https://bestredminetheme.com/boostmine/) - Tema colorido, audaz, corporativo y adaptable para Redmine, personalizable según tus necesidades.
- [Zenmine](https://bestredminetheme.com/zenmine-redmine-theme/) - Tema minimalista, sencillo, claro y adaptable para Redmine, compatible con varios plugins.

## Gemas de Redmine

_Gemas utilizadas en plugins con funcionalidades específicas de Redmine. Usadas por desarrolladores de plugins._

- [redmine_crm](https://rubygems.org/gems/redmine_crm/) - Utilizada por plugins de RedmineUP.
- [redmine_plugin_kit](https://rubygems.org/gems/redmine_plugin_kit) - Base de Redmine para el desarrollo de plugins, incluido soporte para deface.

## Envoltorios de API

- [php-redmine-api](https://github.com/kbsali/php-redmine-api) - Un cliente simple de la API de Redmine en PHP, orientado a objetos.
- [python-redmine](https://github.com/maxtepkeev/python-redmine) - Python Redmine es una biblioteca para comunicarse con una aplicación de gestión de proyectos Redmine.
- [redmine-net-api](https://github.com/zapadi/redmine-net-api) - API .Net para sistemas de gestión de incidencias/tareas de Redmine.

## Alojamiento

_Proveedores de alojamiento de Redmine divididos por país de origen._

- [AlphaNodes](https://alphanodes.com/) - Empresa con sede en Alemania que ofrece alojamiento administrado de aplicaciones Redmine (InHouse o Cloud).
- [A2](https://www.a2hosting.com/redmine-hosting) - Empresa de alojamiento con sede en EE. UU. con paquetes en la nube, incluido Redmine.
- [Docker: redmine](https://hub.docker.com/_/redmine)
- [Docker: sameersbn/redmine](https://github.com/sameersbn/docker-redmine)
- [Redmine Hosting](https://www.redmine-hosting.de/) - Empresa con sede en Alemania que ofrece paquetes de alojamiento de Redmine.
- [RedminePRO](https://redminepro.com/pricing/) - Empresa de alojamiento de Redmine con sede en la India que ofrece paquetes en la nube.
- [RedmineUP](https://www.redmineup.com/) - Empresa de Redmine con sede en Rusia que ofrece alojamiento en la nube de Redmine.
- [RoseHosting](https://www.rosehosting.com/redmine-hosting/) - Empresa de alojamiento con sede en EE. UU. que ofrece paquetes en la nube de Redmine.

## Servicios web basados en Redmine

- [Easy Redmine](https://www.easyredmine.com/)
- [Planio](https://plan.io)

## Libros

_Libros para aprender más sobre Redmine (uso, configuración, desarrollo, etc.)._

- [Konfigurationsmanagement mit Subversion, Maven und Redmine](https://dpunkt.de/produkt/konfigurationsmanagement-mit-subversion-maven-und-redmine/) (DE, publicado en 2013)
- [Mastering Redmine - Second Edition](https://www.packtpub.com/product/mastering-redmine-second-edition/9781785881305) (EN, publicado en 2016)
- [Redmine Cookbook](https://www.packtpub.com/product/redmine-cookbook/9781785286131) (EN, publicado en 2016)
- [Redmine Buch - Praxishandbuch](https://alphanodes.com/de/redmine-buch) - (DE, publicado en 2022)
- [Redmine Plugin Extension and Development](https://www.packtpub.com/product/redmine-plugin-extension-and-development/9781783288748) (EN, publicado en 2014)
- [Redmine - Gerenciamento flexível de projetos](https://www.casadocodigo.com.br/products/livro-redmine) (BR, publicado en 2019)

## Otros canales

_Otros canales para aprender más sobre Redmine._

- [Redmine on Reddit](https://www.reddit.com/r/redmine/)
- [Redmine on Stackoverflow](https://stackoverflow.com/questions/tagged/redmine)

## Integraciones de Redmine de terceros

_Aplicaciones de terceros que se integran con Redmine._

- [Drupal Integration with Redmine](https://drupalintegration.com/app/redmine)
- [Documentación de GitLab sobre el seguimiento de incidencias externo Redmine](https://docs.gitlab.com/ee/user/project/integrations/redmine.html)
- [Documentación de LambdaTest sobre la integración con Redmine](https://www.lambdatest.com/support/docs/redmine-integration/)
- [Documentación de Test Rail sobre la integración con Redmine](https://support.gurock.com/hc/en-us/articles/7689725559188-Integrate-with-Redmine)

## Contribuir

¡Las contribuciones son muy bienvenidas!

Por favor, echa un vistazo a las directrices de [CONTRIBUTING](https://github.com/alexandermeindl/awesome-redmine/blob/main/CONTRIBUTING.md).
