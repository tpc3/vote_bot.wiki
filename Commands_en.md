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

![vote1](https://alpharomeo323.github.io/images/404_reference/vote1.png)

Next one is an vote example of maximum choices.

![vote2](https://alpharomeo323.github.io/images/404_reference/vote2.png)

Push a button of the desired choice to vote/unvote.
voting causes immediate update of numbers of votes and percentage of votes[^1].  
To end/restart vote, push "End/Restart" button.

![vote3_voted](https://alpharomeo323.github.io/images/404_reference/vote3_voted.png)

### Add Description

Add

```
-d [Description]
```
to make a description of a vote.

![vote3](https://alpharomeo323.github.io/images/404_reference/vote3.png)

### Enable Multi-selection

Add

```
-x [Max number of selection]
```
to enable Multi-selection.

![vote7](https://alpharomeo323.github.io//images/404_reference/vote7.png)

If you select more than the Max number(If not specified, it's 1), the bot warns about it in DM.

![vote_error](https://alpharomeo323.github.io/images/404_reference/vote_error.png)

If you want to make a vote that it's valid to select a same option multiple times, add

```
-p
```
as well.[^2]

![vote8](https://alpharomeo323.github.io/images/404_reference/vote8.png)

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

![vote6](https://alpharomeo323.github.io/images/404_reference/vote6.png)

Result is shown when you end the vote.

![vote6_voted](https://alpharomeo323.github.io/images/404_reference/vote6_voted.png)


[^1]: The sum of percentages may not add up to 100% due to the cut off after decimal point.
[^2]: In this case, you cannot unvote.