Simple Azure Virtual Machines Manager (SAVMM) was developed with one thing in mind. It must be deployable to Windows Azure with no costs. It means that it uses only Azure services, which are free at some level. SAVMM requires following services:
* Web Sites - it is possible to have 10 free web sites, if you don't require custom domain.
* Active Directory - it is required for authentication and you can create as many Active Directories as you want for free. There is always created at least one Active Directory per subscription and this one is used for authentication to full Windows Azure portal.

## Setup

After downloading and unzipping SAVMM release file there must be setup following things:
* [Setup management certificate](Setup_management_cetificate)
* [Setup Active Directory](Setup_active_directory)
* [Deploy Web site](Deploy_web_site)