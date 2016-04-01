The **application_config.yml** file allows to specify several settings for a LOEP application (or LOEP instance).  
According to the [installation instructions](https://github.com/agordillo/LOEP/wiki/LOEP-Installation), this file should be placed in /config/application_config.yml.  
This document explains the different options that can be specified in the application_config.yml file and how to fill it.  

The file contains two main blocks of settings: "development" and "production".  
The settings inside the development block will only be applied when the rails environment is development, while the production settings will be used when the rails environment is production.   
  

In the following table, all the possible settings are described:   


| Key           | Description |
|:-------------:|:-------------|
| domain      | The domain of the LOEP application. It's used to build absolute paths. Example of possible values: localhost:8080, loep.global.dit.upm.es, etc. |

 
More settings related to specific services can be included in the **application_config.yml** file.  
If these options are not indicated the LOEP application will operate without any troubles, but some services will not be available.  


# LOEP additional Services

 1. <a href="#recaptcha">Google Recaptcha</a>

**********************************************************************

## <a name="recaptcha">Google Recaptcha</a>
Configure the Google Recaptcha service (https://www.google.com/recaptcha) for protecting the website from spam.
To enable this service, you should get a public and private key from https://www.google.com/recaptcha and include them in the application_config.yml file.    

| Key           | Description |
|:-------------:|:-------------|
| recaptcha[public_key]      | Public key obtained from https://www.google.com/recaptcha |
| recaptcha[private_key]      | Private key obtained from https://www.google.com/recaptcha |