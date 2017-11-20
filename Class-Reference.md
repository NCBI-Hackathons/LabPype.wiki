`labpype.widget` has the following classes for making new widgets. You can directly import them from `labpype.widget`. Alternatively, you can also import them from their own modules.

* `labpype.widget.widget`
    * [[Widget|class-reference#widget-class]]
* `labpype.widget.dialog`
    * [[Dialog|class-reference#dialog-class]]
* `labpype.widget.link`
    * [[ANCHOR_REGULAR|class-reference#anchor_regular-class]]
    * [[ANCHOR_SPECIAL|class-reference#anchor_special-class]]
    * [[ANCHOR_ALL|class-reference#anchor_all-class]]
    * [[ANCHOR_NONE|class-reference#anchor_none-class]]
* `labpype.widget.field`
    * [[BaseField|class-reference#basefield-class]]
    * [[BooleanField|class-reference#booleanfield-class]]
    * [[LineField|class-reference#linefield-class]]
    * [[TextField|class-reference#textfield-class]]
    * [[IntegerField|class-reference#integerfield-class]]
    * [[FloatField|class-reference#floatfield-class]]
    * [[ChoiceField|class-reference#choicefield-class]]

The documentation of some of the classes has three parts: "Inheritance Guide", "Example", and "APIs". "Inheritance Guide" lists all the class attributes and instance methods need to be implemented when creating a subclass. "Example" shows a simple case of creating subclasses. "APIs" lists all the useful methods that you may need when implementing the methods for the subclasses.


`Widget` class
---
`Widget` is the common base class of all the widgets. You will need to specify some class attributes and implement some methods for the child classes.

### Inheritance Guide
For convenience, we will use the name `Widget` as the class name for all the following class attributes and `widget` as the corresponding object name for the methods, while they actually mean the child class that you inherit from `Widget` and the object from that child class. For example, we can create a widget class called `FirstWidget` whose class attribute `FirstWidget.NAME` is `"Awesome Widget"`. Here, `FirstWidget` is the class you inherit from `Widget` and whose class attributes are assigned.
```python
class FirstWidget(Widget):
    NAME = "Awesome Widget"
```
Note that you should never change the values of class attributes of `Widget`.

#### *class attribute* `Widget.NAME`
Default:  `""`

#### *class attribute* `Widget.DIALOG`
Default: `None`

#### *class attribute* `Widget.THREAD`
Default: `False`

#### *class attribute* `Widget.INTERNAL`
Default: `None`

#### *class attribute* `Widget.INCOMING`
Default: `None`

#### *class attribute* `Widget.OUTGOING`
Default: `None`

#### *class attribute* `Widget.SINGLETON`
Default: `False`

#### *instance method* `widget.Name()`
Default behavior: return `Widget.NAME`

#### *instance method* `widget.Save()`
Default behavior: return JSON formatted str from dumping all the data

#### *instance method* `widget.Load(f)`
Default behavior: return the parsed JSON document 

#### *instance method* `widget.Init()`
Default behavior: none

#### *instance method* `widget.Exit()`
Default behavior: none

#### *instance method* `widget.Reset()`
Default behavior: none

#### *instance method* `widget.Task()`
Default behavior: return `False`

### Example

### APIs
#### *instance method* `widget.IsState(state)`

`Dialog` class
---
`Dialog` is the common base class of all the dialogs. You will need to specify some class attributes and implement some methods for the child classes.

### Inheritance Guide
For convenience, we will use the name `Dialog` as the class name for all the following class attributes and `dialog` as the corresponding object name for the methods, while they actually mean the child class that you inherit from `Dialog` and the object from that child class.

#### *class attribute* `Dialog.AUTO`
Default: `True`

#### *class attribute* `Dialog.SIZE`
Default: `None`

#### *class attribute* `Dialog.ORIENTATION`
Default: `wx.VERTICAL`

#### *class attribute* `Dialog.MARGIN`
Default: `2`

#### *class attribute* `Dialog.LABEL_WIDTH`
Default: `80`

#### *class attribute* `Dialog.LINE_HEIGHT`
Default: `20`

#### *instance method* `dialog.Initialize(Sizer)`
Default behavior: none

#### *instance method* `dialog.Finalize(Sizer)`
Default behavior: add standard buttons. See `Dialog.AddStdButton(sizer)`

#### *instance method* `dialog.GetData()`
Default behavior: none

#### *instance method* `dialog.SetData()`
Default behavior: none

### Example

### APIs
#### *instance method* `dialog.DisableCanvas()`
Disable the main canvas. This method is used together with `dialog.EnableCanvas()`
#### *instance method* `dialog.EnableCanvas()`
Enable the main canvas. This method is used together with `dialog.DisableCanvas()`
#### *instance method* `dialog.AddStdButton(sizer)`
Add standard buttons to the dialog. This is the default behavior of `dialog.Finalize(Sizer)`. Therefore, you normally wouln't need to call this method unless you override `dialog.Finalize(Sizer)`.


Anchor Type classes
---

#### `ANCHOR_REGULAR` class

#### `ANCHOR_SPECIAL` class

#### `ANCHOR_ALL` class

#### `ANCHOR_NONE` class


Data field classes
---

#### `BaseField` class

#### `BooleanField` class

#### `LineField` class

#### `TextField` class

#### `IntegerField` class

#### `FloatField` class

#### `ChoiceField` class
