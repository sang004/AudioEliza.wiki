These controllers are called depending on what type of medium was used to communicate with the bot, either in text messaging or calling of Skype.  

#### * CallingController.cs  
It starts with __[BotAuthentication]__ which automatically picks up the <MicrosoftAppId> and <MicrosoftAppPassword> from __Web.config__. From its constructor, it initiates a new _simplecallbot_ object. 
```Csharp
        public CallingController() : base()
        {
            CallingConversation.RegisterCallingBot(c => new simplecallbot(c));
        }
```

So based on the endpoint called by the bot, either _[Route("callback")]_ or _[Route("call")]_.
```Csharp
        // Callback to the user
        [Route("callback")]
        public async Task<HttpResponseMessage> ProcessCallingEventAsync()
        {
            return await CallingConversation.SendAsync(Request, CallRequestType.CallingEvent);
        }

        // Incoming call events
        [Route("call")]
        public async Task<HttpResponseMessage> ProcessIncomingCallAsync()
        {
            return await CallingConversation.SendAsync(Request, CallRequestType.IncomingCall);
        }
```


#### * MessagesController.cs  
If the user text messages the bot, this controller will be activated. _[BotAuthentication]_ is also present in this script. Below is the first function that starts it all, input being [_activity_](https://docs.microsoft.com/en-us/bot-framework/dotnet/bot-builder-dotnet-activities) which contains message string we need to determine what to do next.  

```Csharp
        public async Task<HttpResponseMessage> Post([FromBody]Activity activity)
        {
```

Firstly we check check the user's response to the HeroCard posted by _simplecallbot_.  In this case, we are checking 2 variables on the botState.  
1. _activeMode_ - retreived from HeroCard, either call / record  
2. _activeAcc_ - retrieved from subsequent message, 'as <NAME>'  

The Herocard sends back the user's response in user activity as well, similar to how we will be able to see the _activeAcc_'s normal text message response. When response is received, we use functions in [_BotStateEdit_](https://github.com/sang004/bot/wiki/Utility#-botstateeditcs) to edit the [BotState](https://docs.microsoft.com/en-us/bot-framework/dotnet/bot-builder-dotnet-state).   
```Csharp
            //get current botstate userdata and see if the settings required configuration, else give generic response
            string currMode = BotStateEdit.getUserData(activity, "activeMode", ref retries);
            string currAcc = BotStateEdit.getUserData(activity, "activeAcc", ref retries);

            if (currMode == null || currAcc == null)
            {
                if (activity.Text.ToLower().Contains("call") || activity.Text.ToLower().Contains("record"))
                {
                    BotStateEdit.setUserData(activity, "activeMode", activity.Text.ToLower(), ref retries);
                }
                else if (activity.Text.ToLower().Contains("as"))
                {
                    string acc = (activity.Text.ToLower()).Split(' ')[1];
                    BotStateEdit.setUserData(activity, "activeAcc", acc, ref retries);
                }
            }
```

 