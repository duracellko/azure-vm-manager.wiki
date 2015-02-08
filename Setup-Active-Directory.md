Windows Azure Active Directory manages users, who can access your Simple Azure Virtual Machines Manager. In current version all users in your Active Directory can access SAVMM and no Access Control List is supported. Maybe in future version.

By default each subscription contains at least 1 Active Directory. You can use this one or create completely new Active Directory. In following description I use existing Active Directory.

## Create Active Directory application

Open [Windows Azure Management Portal](https://manage.windowsazure.com/). Open **Active Directory** section.

![Azure Active Directory](Setup_Active_Directory/azure_active_directory.png)

Select Active Directory you want to use for authentication and go to **Applications** tab.

![Active Directory applications](Setup_Active_Directory/active_directory_applications.png)

Click **Add an application** button. Select **Add an application my organization is developing**.

![Active Directory application type](Setup_Active_Directory/active_directory_application_type.png)

Specify name of the application and select that it is web application.

![Active Directory application name](Setup_Active_Directory/active_directory_application_name.png)

On the next page specify following settings:
* **Sign-on URL**: URL of your application, where you plan to deploy SAVMM. Don't forget to specify HTTPS protocol.
* **App ID URI**: unique identifier of your application. It can be same as application URL (Sign-on URL).

![Active Directory application properties](Setup_Active_Directory/active_directory_application_properties.png)

![Active Directory application created](Setup_Active_Directory/active_directory_application_created.png)

## Update Web.config

In Windows Azure Portal open Active Directory Application you just created. In bottom bar click **View Endpoints**.

![Active Directory endpoints](Setup_Active_Directory/active_directory_endpoints.png)

Copy **Federation Metadata Document** URL to clipboard.

Open **Web.config** file in **Web** folder of deployment package.

Find setting **ida:FederationMetadataLocation** and set value attribute to URL **Federation Metadata Document** from previous step.

	<appSettings>
		...
		<add key="ida:FederationMetadataLocation" value="https://login.windows.net/47331a76-e3e0-43e1-ac26-acd114538ef8/federationmetadata/2007-06/federationmetadata.xml" />
	</appSettings>

Find element **system.identityModel** and go to element _system.identityModel/identityConfiguration/securityTokenHandlers/securityTokenHandlerConfiguration/audienceUris/add_ and set **value** attribute to **App ID URI** you specified, when creating Active Directory Application. If you don't remember, you can find it in **Configuration** tab of you Active Directory Application.

	<system.identityModel>
		<identityConfiguration>
			<securityTokenHandlers>
				<securityTokenHandlerConfiguration>
					<issuerNameRegistry type="Duracellko.WindowsAzureVmManager.Identity.CacheIssuerNameRegistry, Duracellko.WindowsAzureVmManager.Identity" />
					<audienceUris>
						<add value="https://duracellko-servers.azurewebsites.net/" />
					</audienceUris>
					<certificateValidation certificateValidationMode="None" />
				</securityTokenHandlerConfiguration>
				<add type="System.IdentityModel.Services.Tokens.MachineKeySessionSecurityTokenHandler, System.IdentityModel.Services, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" />
				<remove type="System.IdentityModel.Tokens.SessionSecurityTokenHandler, System.IdentityModel, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" />
			</securityTokenHandlers>
		</identityConfiguration>
	</system.identityModel>

Find **wsFederation** element in **system.identityModel.services** element. Change following attributes:
* **issuer**: replace {active_directory_id} with unique identifier from **Federation Metadata Document** URL that can be found in **View Endpoints** window.
* **realm**: set to **App ID URI** (from Configuration tab).

Web.config fragment

	<system.identityModel.services>
		<federationConfiguration>
			<cookieHandler requireSsl="true" />
			<wsFederation passiveRedirectEnabled="true" issuer="https://login.windows.net/47331a76-e3e0-43e1-ac26-acd114538ef8/wsfed" realm="https://duracellko-servers.azurewebsites.net/" requireHttps="true" />
		</federationConfiguration>
	</system.identityModel.services>

Save Web.config file.

## Create new user

In Windows Azure Portal open Active Directory section and open Active Directory you use for authentication.
Open **Users** tab.

![Active Directory users](Setup_Active_Directory/active_directory_users.png)

Click **Add user** at bottom bar.
Select option "New user in your organization" and type user name.

![add user](Setup_Active_Directory/add_user.png)

On the next page enter user details.

![add user details](Setup_Active_Directory/add_user_details.png)

On next page click **create**.

![add user finish](Setup_Active_Directory/add_user_finish.png)

On the next page user password is shown. Either save it in safe place or send it to a specific email. Keep in mind that this is temporary password and user will be asked to change it after first login.

![add user password](Setup_Active_Directory/add_user_password.png)

Now user is created. This user can login to your Simple Azure Virtual Machine Manager.

Next step is to [Deploy Web site](Deploy web site)
