When configuring a new API connection in identityServer4, you can get an error:
> WWW-Authenticate: Bearer error="invalid_token", error_description="The audience is invalid"


To avoid the error, Audience should be consistently added in 4 places


1.  In My (e.g. MVC) client as custom Scope :

`	app.UseOpenIdConnectAuthentication(new OpenIdConnectOptions`  
	`{`  
		`Authority = Configuration["IdpAuthorityAddress"],`  
		`ClientId = "my_web_ui_id",`  
	  `Scope = { "openid", "profile", "offline_access", "MyApi" },               `  
	`//other properties removed for brevity...`  
	`});`  


2.In API application as ApiName
    `  var identityServerAuthenticationOptions = new IdentityServerAuthenticationOptions()//Microsoft.AspNetCore.Builder.IdentityServerAuthenticationOptions`  
            `{`  
                `Authority = Configuration["Authentication:IdentityServer:Authority"],`  
                `RequireHttpsMetadata = false,`  
                `EnableCaching = false,`  
                `ApiName = "MyApi",`  
                `ApiSecret = "MyApiSecret"`  
            `};`  

3.    In IdentityServer \IdentityServerHost\Configuration\Clients.cs (or corresponding Clients entry in the database) in AllowedScopes property

	    ` var client = new Client`  
	            `{`  
	                `ClientId = clientId,`  
	`//other properties removed for brevity...`  
	                `AllowedScopes =`  
	                `{`
	                    `IdentityServerConstants.StandardScopes.OpenId,`  
	                    `IdentityServerConstants.StandardScopes.Profile,`  
	                    `//IdentityServerConstants.StandardScopes.Email,`    
	                    `IdentityServerConstants.StandardScopes.OfflineAccess,`   
	                    `"MyApi",`  
	                  `},`  
	            `};`
	
	4.In IdentityServer \IdentityServerHost\Configuration\Resources.cs (or corresponding ApiResource entry in the database) 
` var apiResource = new ApiResource`
            `{`  
                `Name = "MyApi",`  
                `ApiSecrets =`    
                `    { `  
                    `    new Secret("MyApiSecret".Sha256())`  
                `    },`  
                `UserClaims =`  
                `    {`  
                    `   JwtClaimTypes.Name,`  
                    `   JwtClaimTypes.Profile,`  
                  `  },`  
            `};`  

Similar issue was reported in https://stackoverflow.com/questions/44909140/the-audience-is-invalid-error 
