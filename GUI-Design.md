The GUI should achieve the following linear tasks:

- Choose an image to flash
- Confirm a hash
- Choose one or more drives to flash on
- Show progress
- Confirm success

While:

- Being native GTK3
- Feeling at-home in GNOME and Pop!_OS
- Using standard widgets and patterns

# Spec

The GUI should be styled like a [Gtk Action Dialog](https://developer.gnome.org/hig/stable/dialogs.html.en#action-dialogs).

Titles should have a `.h2` GTK Style Class, with an accompanying `DIALOG` size icon and helper text if appropriate. See [an example of this pattern](https://github.com/elementary/installer/blob/98d3d41ec845105809e3f7f6fa4181ad4cab454e/src/Views/SuccessView.vala#L29), including proper margins and alignments, in the elementary Installer.

The suggested forward action at the end of the headerbar should include a `.suggested` class, and only be `sensitive` when it can be used.

The window contents should be in a GTK Stack with a transition type of `SLIDE_LEFT_RIGHT`.

## Choose an Image

```
______________________________________________________________
|                                                            |
|  [ Cancel ]                                      [ Next ]  |
|____________________________________________________________|
|                                                            |
|  ICON  Choose an image                                     |
|  ICON                                                      |
|        Select the .iso or .img you want to flash. You can  |
|        also plug your USB drives in now.                   |
|                                                            |
|                      [ Choose Image ]                      |
|                                                            |
|            [ SHA256 v ] abcdef1234567899abcdef             |
|____________________________________________________________|
```


- Icon: `application-x-cd-image`
- Primary label: `Choose an image`
- Secondary label: `Select the .iso or .img you want to flash. You can also plug your USB drives in now.`

Then a centered button with a label: `Choose Image`

Beneath, a Gtk ComboBox with SHA256, SHA1, MD5, and any other appropriate has types, then a label with the calculated hash.

## Select Drives

## Progress

## Success

# Sketches

Here are some rough initial sketches of the flow. Higher-fidelity sketches to come.

![sketches](https://i.imgur.com/4De6pm6.jpg)

