# Dialog Choices

Ever used Lua Cutscene? Ever used Prismatic Helper for cutscenes?

If so, you'll know that there is no choice option inside Prismatic Helper... That's inconvenient.

...Well, there is now.

Inside your dialog, use the following command to build up choices system:

```
{corre_choice displayText targetDialog}
```

displayText: the dialog ID of the text used to show the option contents

targetDialog: the dialog ID of which the option should jump to, if empty, this option will end the cutscene directly

Example:

```
main_dialog=
[madeline left normal]
Hello there, I am {+madeleine}!
{corre_choice choice1 target1}
{corre_choice choice2 target2}
{corre_choice endDialog}

choice1=
[madeline left normal]
I'm so happy to be here!

choice2=
[madeline left upset]
I'm not happy to be here...

target1=
[theo left yolo]
Great to hear that, {+madeline}!

target2=
[theo left concerned]
Are you alright, dear?

endDialog=
[madeline left distracted]
You know what? I think I'm okay with not having a conversation.
[theo right concerned]
What?
```

# Dialog Session Setting

Set a session value (slider / counter) by using:

```
{corre_setslider slider_name value}
{corre_setcounter counter_name value}
```

For example:
```
{corre_setslider sliderA 5.5}
{corre_setcounter counterB 2}
```

# Map Icon Size Unlock

Generally when you have a map icon bigger than 200px squared, it'd be scaled automatically to fit the maximum size, which sometimes, is inconvenient.

So, now the feature is updated as per requested to "unlock the map icon size".

The usage is pretty simple: Put this into your MapName.meta.yaml:

```YAML
UnlockIconSize: true
```