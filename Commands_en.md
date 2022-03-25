TO-DO: Replace screenshots containing Japanese

# Command Reference

## Default Prefix

Default Prefix is `~`.

## help

Display help.
```
~help
```

## ping
return "pong."
```
~ping
```
![pingpong](https://alpharomeo323.github.io/images/404_reference/ping.png)

## vote
Start vote.

### Basics
input
```
~vote [Title of a vote] [choice1] [choice2] ... (up to 20 choices)
```

to make a vote.

![vote1-en](https://user-images.githubusercontent.com/88263340/160117078-677685d5-349c-4bd4-b174-b2e64b33f6ad.png)

Next one is an vote example of maximum choices.

![vote2-en](https://user-images.githubusercontent.com/88263340/160117271-0cd2e7bc-8bbf-41fc-9946-0cbfa041b9a0.png)

Push a button of the desired choice to vote/unvote.
voting causes immediate update of numbers of votes and percentage of votes.
(The sum of percentages may not add up to 100% due to the cut off after decimal point.) 
To end/restart vote, push "End/Restart" button.

![vote1-voted-en](https://user-images.githubusercontent.com/88263340/160119460-ca772d9e-ba3a-4e06-b115-ac42b69a54a8.png)

### Add Description

Add

```
-d [Description]
```
to make a description of a vote.

![vote3-en](https://user-images.githubusercontent.com/88263340/160117900-07b9332b-4f77-4c68-ab74-ed67716f12fd.png)

### Enable Multi-selection

Add

```
-x [Max number of selection]
```
to enable Multi-selection.

![vote4-en](https://user-images.githubusercontent.com/88263340/160117947-f5f60fb5-1f9c-4138-a07a-e890f78e7972.png)

If you select more than the Max number(If not specified, it's 1), the bot warns about it in DM.

![vote_error](https://alpharomeo323.github.io/images/404_reference/vote_error.png)

If you want to make a vote that it's valid to select a same option multiple times, add

```
-p
```
as well. In this case, **you cannot unvote**.

![vote5-en](https://user-images.githubusercontent.com/88263340/160117984-1b0bb368-279e-4c19-a77c-958531041d27.png)

### Set a due

Add

```
-t [Due written in RFC3339]
```
to end a vote automatically when it's due.

![vote4](https://alpharomeo323.github.io/images/404_reference/vote4.png)

The way RFC3339 works is explained in [here](https://medium.com/easyread/understanding-about-rfc-3339-for-datetime-formatting-in-software-engineering-940aa5d5f68a). Technical detail [here](https://datatracker.ietf.org/doc/html/rfc3339).

### Restrict unvote

Add

```
-n
```
to restrict unvote.

The bot will warn you in DM if you try to unvote in this case.

![vote_error2](https://alpharomeo323.github.io/images/404_reference/vote_error2.png)

### Anonymous Voting

Add

```
-a
```
to NOT record who voted.

![vote5](https://alpharomeo323.github.io/images/404_reference/vote5.png)

### Mask Progress

Add

```
-m
```
to hide the progress.

![vote6-en](https://user-images.githubusercontent.com/88263340/160118002-3c34a41c-a404-4da0-bf91-7d47fcc392c5.png)

Result is shown when you end the vote.

![vote6-voted-en](https://user-images.githubusercontent.com/88263340/160118203-8c737886-8da4-4e61-8f51-0a79b734a3f1.png)