#### * ElizaDialog
A trial run of the bot framework led us to an attempt of trying to turn the good old Eliza chat bot into an audio one.

So first create an array of reflects that turns "you" to "me", "yours" to "my" etc

[line 34]

```Csharp public void BuildReflection()
 {
 reflection.Add("am", "are");
 reflection.Add("was", "were");
 reflection.Add("i", "you");
 reflection.Add("i'd", "you would");
 reflection.Add("i've", "you have");
 reflection.Add("i'll", "you will");
. . .
```
[line 52]

```Csharp
public void BuildPsychobabble()
 {

List&amp;amp;amp;lt;string&amp;amp;amp;gt; response1 = new List&amp;amp;amp;lt;string&amp;amp;amp;gt;(new string[3] {"Why do you need {0}?",
 "Would it really help you to get {0}?",
 "Are you sure you need {0}?" });
 psychobabble.Add(@"I need (.*)", response1);

List&amp;amp;amp;lt;string&amp;amp;amp;gt; response2 = new List&amp;amp;amp;lt;string&amp;amp;amp;gt;(new string[3] {"Do you really think I don't {0}?",
 "Perhaps eventually I will {0}.",
 "Do you really want me to {0}?" });
 psychobabble.Add(@"Why don'?t you (.*)", response2);&amp;amp;amp;nbsp;
. . .

```
[line 20]And a match in sentence

```Csharp
public List&amp;amp;lt;string&amp;amp;gt; target = new List&amp;amp;lt;string&amp;amp;gt;(new string[34] {
 @"I need (.*)", @"Why don'?t you (.*)", @"Why can'?t I (.*)", @"I can'?t (.*)", @"I am (.*)", @"Are you (.*)", @"What (.*)", @"How (.*)",
 @"Because (.*)", @"(.*) sorry (.*)", @"Hello (.*)", @"I think (.*)", @"(.*) friend (.*)", @"Yes", @"(.*) computer (.*)", @"Is it (.*)", @"It is (.*)",
 @"Can you (.*)", @"Can I (.*)", @"You are (.*)", @"I don'?t (.*)", @"I feel (.*)", @"I have (.*)", @"I would (.*)", @"Is there (.*)",
 @"My (.*)", @"You (.*)", @"Why (.*)", @"I want (.*)", @"(.*) mother (.*)", @"(.*) father (.*)", @"(.*) child (.*)", @"bye", @"(.*)"});
```
[line 270] So the main code, every sentence that comes through will be checked

```Csharp
foreach(string pattern in target)
 {
   if (Regex.IsMatch(text, pattern, RegexOptions.IgnoreCase))
   {
     response = RandomResponse(pattern);
     result.Add(response);
     foreach (Match match in Regex.Matches(text, pattern, RegexOptions.IgnoreCase))
     {
       result.Add(Reflect(match.Groups[1].Value));
     }
     break;

   }
 }
string retVal = string.Format(result[0], result[1]);
```
[line 249] So every sentence that comes in to the main function will be matched up against our sentence classification in the "target" List. The returned pattern will be passed into 'RandomResponse' function:

```Csharp

  static Random rnd = new Random();

  public string RandomResponse(string key)
 {
   List&amp;lt;string&amp;gt; response = psychobabble[key];
   int index = rnd.Next(response.Count);
   return response[index];
 }

```
where the pattern will be used as a hash's key from 'psychobabble' hash.The result will be a list of response.

[line 256] The whole sentence will then be checked for any adjectives and reflected by:

```Csharp

 public string Reflect(string match)
 {
   string[] tokens = match.ToLower().Split();
   for (int i = 0; i &amp;lt; tokens.Length; i++)
   {
     string token = Regex.Replace(tokens[i], @"[^\w\s]", "");
     if (reflection.ContainsKey(token))
     {
       tokens[i] = tokens[i].Replace(token, reflection[token]);
     }
   }
 return string.Join(" ", tokens);
 }

```
Finally, it can be used in our 'simplecallbot.cs' class:

```Csharp

 private Dialogs.ElizaDialog ED = new Dialogs.ElizaDialog();

string output = await ED.Reply(bingresponse);
```