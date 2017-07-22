#### * ElizaDialog

#### * LuisDialog
First, you have to set up your connection to __LUIS__.
```Csharp
namespace callbot.Dialogs
{
    [Serializable]
    [LuisModel("<LUIS_MODEL_ID>", "<LUIS_MODEL_KEY>")]

    public class LuisDialog: LuisDialog<object>
    {
```

Then you would want to set up the _intents_(topics) that LUIS has in its database.

![image](https://user-images.githubusercontent.com/8624828/27846372-6ae2000e-6169-11e7-97a5-9c2d3383ad4a.png)

When LUIS detects that the keywords are part of the "AboutMe" intent, it will post back sentences to the bot, with the '@' symbol, it will return a list.

```Csharp
        [LuisIntent("None")]
        public async Task None(IDialogContext context, LuisResult result)
        {
            await context.PostAsync("Microsoft, why is the documentation so unclear?");

            context.Wait(MessageReceived);  
        }

        [LuisIntent("AboutMe")]
        public async Task AboutMe(IDialogContext context, LuisResult result)
        {
            await context.PostAsync(@"Hello, I am one");
            await context.PostAsync(@"I am none, I am all");

            context.Wait(MessageReceived);
        }
```

You could also check the entities that resides in the topic by reading variables that are stored in the _LuisResult_ object.

```Csharp
        [LuisIntent("MedicHelp")]
        public async Task MedicHelp(IDialogContext context, LuisResult result)
        {

            var entities = new List<EntityRecommendation>(result.Entities);
            foreach (var entity in result.Entities)
            {
                switch (entity.Type)
                {
                    case "MedicDescription":
                        EntityRecommendation sick;
                        if (result.TryFindEntity("MedicDescription", out sick)) {
                            await context.PostAsync(@"mp3test");
                        }

                        break;
```