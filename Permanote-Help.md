# Permanote help

Hopefully the use of Permanote is quite self explanatory! There is no concept of 'notebooks' - simply create a new Sandstorm grain for each notebook you need.

## Editing notes

You can edit your notes using **Markdown**. The app uses [Python Markdown](http://pythonhosted.org/Markdown/).

**Syntax highlighting** is supported. Use fenced code blocks as [described here](https://pythonhosted.org/Markdown/extensions/fenced_code_blocks.html).

**Image uploading** is supported via the jquery inline-attachment plugin. You can either:

1. Copy and paste an image into the editor
2. Drag and drop an image from your file manager

~~**Embedding of rich media** (e.g. YouTube videos) is supported through [Micawber](https://github.com/coleifer/micawber). Simply paste in the link for the item you want and Micawber will embed and render the content within your note. Here's a list of [Micawber providers](https://github.com/coleifer/micawber/blob/764e7c9039e251e9700f44d607c89568b708c261/micawber/providers.py).~~

(Micawber has been disabled until I can work out how to get Sandstorm to do outbound requests)

## Keyboard shortcuts

Permanote has a couple of keyboard shorcuts:

- ctrl + q = create a new note
- super (or windows key) + enter = submit note currently being edited
- (More shortcuts are planned)

