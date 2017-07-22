Encountered problems? No worries.

# Non-scary errors  
1. [ngrok error 401](#ngrok-error-401)  
2. [ngrok error 401](#ngrok-error-500)  
3. [SpeechClient error](#speechclient-error)
4. [Run error](#bot-start-error)  
5. [Azure - bot cannot receive calls](#azure-deployment-error)

## ngrok error 401
Did you set your bot credentials on your __Web.config__ against the bot framework portal? Its most likely different, make it the same.  


## ngrok error 500
Check if you have Visual Studio in __Administrator__ privilege.  


## SpeechClient error
Instead of your bot's webpage, an error page of _"a procedure imported by 'SpeechClient.DLL' could not be loaded"_ appeared! BingSpeech requires a specific module 'websocket' that is only present in **Windows 8 and above**.   


## Bot start error
Cannot start start on <address:3999>? Make sure that all browsers( webkit ) that are opened by Visual Studios is closed.

## Azure Deployment Error  
Your code is on the cloud, you need to debug it, but how?  
First enable remote debugging on your app service on Azure portal and save settings.  
![image](https://user-images.githubusercontent.com/8624828/27846165-fcbc4ce8-6167-11e7-9bf4-124b2e1e52af.png)  

Use visual studio remote debugger, with your solution opened, open the _Cloud Explorer_ panel, right click the app service where your code lives and click on _Attach Debugger_.  
![image](https://user-images.githubusercontent.com/8624828/27846109-73fc0eca-6167-11e7-87a5-3283b3957e2d.png)  
