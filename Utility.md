In this folder we store static class with static functions to keep our code tidy. Functions that have no dependencies will be placed here.  

#### * BotStateEdit.cs
In this class we keep functions required to modify [botState data](https://docs.microsoft.com/en-us/bot-framework/dotnet/bot-builder-dotnet-state). With every bot, you can store variables that is specific to each user, identified by participant id that is present in either an _activity_ / _event_ object. These variables are persistent throughout different conversations and throughout the bot's life. (bot that lives on the bot framework site)

From the _simplecallingbot_ the only variable that is available to us without extra step would be the event objects. It contains a list variable of participants that consist of details from everybody in the call (including the bot itself), from it we can extract the participant id which is a hash value.

```Csharp
        public static string getUserData(IEnumerable<Participant> p, string field, ref int count)
        {

        public static string setUserData(IEnumerable<Participant> p, string field, ref int count)
        {
            StateClient stateClient = new StateClient(new MicrosoftAppCredentials(microsoftAppId, microsoftAppPassword));
            BotData userData = stateClient.BotState.GetUserDataAsync("skype", p.ElementAt(0).Identity).Result;

            stateClient.BotState.SetUserDataAsync("skype", p.ElementAt(0).Identity, userData);
```

From the [_messageController_](https://github.com/sang004/bot/wiki/Controllers#-messagescontrollercs) we have access to _activity_ object, so we can just use it to get our parameters required for GetUserDataAsync().

```Csharp
        // overloaded getUserData function that uses activity from IMessage
        public static string getUserData(Activity activity, string field, ref int count)
        {

        // overloaded setUserData function that uses activity from IMessage
        public static string setUserData(Activity activity, string field, ref int count)
        {
            StateClient stateClient = activity.GetStateClient();
            BotData userData = stateClient.BotState.GetUserDataAsync(activity.ChannelId, activity.From.Id).Result;

            stateClient.BotState.SetUserDataAsync(activity.ChannelId, activity.From.Id, userData);
```

```Csharp
            output = userData.GetProperty<string>(field);
            return output;
```

While setting the data, a common error that occurs when setting Botstate would be simultaneous access where "HTTP status code 412 Precondition Failed" is returned. This can be handled by using a try/catch loop where if it fails, it will wait 300ms before trying to update the BotState again.
```Csharp
            try
            {
                userData.SetProperty<string>(field, value);
                stateClient.BotState.SetUserDataAsync("skype", p.ElementAt(0).Identity, userData);
            }
            catch (HttpOperationException)
            {
                if (count < limit)
                {
                    count++;
                    Thread.Sleep(300);
                    return setUserData(p, field, value, ref count);
                }
            }
            return "1";
```

#### * Replies.cs
Functions here assist in creating messages, prompts and playprompts instances.
Replying to the caller can occur in 2 different ways, either by synthetic voice or by an audio clip.

The most straight forward method would be the built-in synthesized voice by creating a prompt using string of the sentence to be said and the gender of the voice. And return it as a PlayPrompt action.
```Csharp
            var prompt = new Prompt { Value = text, Voice = VoiceGender.Female };
            return new PlayPrompt { OperationId = Guid.NewGuid().ToString(), Prompts = new List<Prompt> { prompt } };
```

Similarly, an audio path can be cast into a System.Uri object and used as a parameter in creation of a Prompt.
```Csharp
            System.Uri uri = new System.Uri(audioPath);

            var prompt = new Prompt { FileUri = uri };
            return new PlayPrompt { OperationId = Guid.NewGuid().ToString(), Prompts = new List<Prompt> { prompt } };
```

Recording is done by the _SetRecord_ function which creates and returns a _Record_ object. Some parameters of Record that requires the most tweaking are __MaxSilenceTimeoutInSeconds__ and __InitialSilenceTimeoutInSeconds__, they are the deciding factor of how fast the caller should respond, which is critical when catering the bot to different demographic and kinds of conversation.

__InitialSilenceTimeoutInSeconds__ -> Maximum initial silence allowed before the recording is stopped.

__MaxSilenceTimeoutInSeconds__ -> Maximum silence allowed after the speech is detected.

```Csharp
        public static Record SetRecord(string id, PlayPrompt prompt, bool playBeep, int maxSilenceTimeout)
        {
            return new Record()
            {
                MaxSilenceTimeoutInSeconds = maxSilenceTimeout,
                OperationId = id,
                PlayPrompt = prompt,
                MaxDurationInSeconds = 8,
                InitialSilenceTimeoutInSeconds = 3,
                PlayBeep = playBeep,
                RecordingFormat = RecordingFormat.Wav,
                StopTones = new List<char> { '#' }
            };
        }
```

The HeroCard used in this bot is generated from the _GenResponseCard_ function, after the credentials and a connector is created, we can then create the card itself. Create _CardAction_ and insert it into _CardButtons_, now the buttons will know how to react when being clicked on. 

Here, we are using 2 parameters which are _text_ and _Buttons_ in the HeroCard.

```Csharp
            List<CardAction> cardButtons = new List<CardAction>();
            CardAction plButton1 = new CardAction()
            {
                Value = "call",
                Type = ActionTypes.PostBack,
                Title = "call"
            };
            CardAction plButton2 = new CardAction()
            {
                Value = "record",
                Type = ActionTypes.PostBack,
                Title = "record"
            };

            cardButtons.Add(plButton1);
            cardButtons.Add(plButton2);

            var heroCard = new HeroCard()
            {
                Text = "Choose your destiny!",
                Buttons = cardButtons
            };

```

Next attach the HeroCard to a IMessageActivity object as an attachment and send it off. Now the caller will receive an alert that a message has been sent from the bot.

![image](https://user-images.githubusercontent.com/8624828/27858898-938f3608-61a9-11e7-916a-1dcecea4f089.png)

```Csharp
            IMessageActivity newMessage = Activity.CreateMessageActivity();
            newMessage.Type = ActivityTypes.Message;
            newMessage.From = new ChannelAccount(botId, ConfigurationManager.AppSettings["BotId"]);
            newMessage.Conversation = new ConversationAccount(false, recipientId);
            newMessage.Recipient = new ChannelAccount(recipientId);

            newMessage.Attachments = new List<Attachment> {
                heroCard.ToAttachment()
            };

            var response = connector.Conversations.SendToConversation((Activity)newMessage);
```