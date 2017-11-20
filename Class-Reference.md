`labpype.widget` has the following classes:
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

You can directly import them from `labpype.widget`. Alternatively, you can also import them from their own modules. This page covers all the methods and attributes that need to be implemented when subclassing them, as well as some methods that, when being overridden, can lead to different behaviors.

<br>

`Widget` class
---
`Widget` is the common base class of all the widgets. You will need to specify some class attributes and implement some methods for the child classes. For convenience, we will use the name `Widget` as the class name for all the following class attributes and methods in this documentation, while it actually means the child class that you inherit from `Widget`. For example, we can create a widget called `FirstWidget` whose class attribute `FirstWidget.NAME` is `"Awesome Widget"`. Here, `FirstWidget` is the class you inherit from `Widget` and whose class attributes are assigned.
```python
class FirstWidget(Widget):
    NAME = "Awesome Widget"
```
Note that you should never change the values of class attributes of `Widget`.

#### *class attritube* `Widget.NAME`
Default:  `""`

#### *class attritube* `Widget.DIALOG`
Default: `None`

#### *class attritube* `Widget.THREAD`
Default: `False`

#### *class attritube* `Widget.INTERNAL`
Default: `None`

#### *class attritube* `Widget.INCOMING`
Default: `None`

#### *class attritube* `Widget.OUTGOING`
Default: `None`

#### *class attritube* `Widget.SINGLETON`
Default: `False`

#### *class method* `Widget.Name()`
Default behavior: return `Widget.NAME`

#### *class method* `Widget.Save()`
Default behavior: return JSON formatted str from dumping all the data

#### *class method* `Widget.Load(f)`
Default behavior: return the parsed JSON document 

#### *class method* `Widget.Init()`
Default behavior: none

#### *class method* `Widget.Exit()`
Default behavior: none

#### *class method* `Widget.Reset()`
Default behavior: none

#### *class method* `Widget.Task()`
Default behavior: return `False`


<br>

`Dialog` class
---

<br>

`ANCHOR_REGULAR` class
---

<br>

`ANCHOR_SPECIAL` class
---

### `ANCHOR_ALL` class

### `ANCHOR_NONE` class

<br>

`BaseField` class
---

### `BooleanField` class

### `LineField` class

### `TextField` class

### `IntegerField` class

### `FloatField` class

### `ChoiceField` class

