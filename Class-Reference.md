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
    * [[BooleanField|class-reference#booleanField-class]]
    * [[LineField|class-reference#lineField-class]]
    * [[TextField|class-reference#textField-class]]
    * [[IntegerField|class-reference#integerField-class]]
    * [[FloatField|class-reference#floatField-class]]
    * [[ChoiceField|class-reference#choiceField-class]]

You can directly import them from `labpype.widget`. Alternatively, you can also import them from their own modules. This page covers all the methods and attributes that need to be implemented when subclassing them, as well as some methods that, when being overridden, can lead to different behaviors.


`Widget` class
---
`Widget` is the common base class of all the widgets. You will need to specify some class attributes and implement some methods for the child classes. For convenience, we will use the name `Widget` as the class name for all the following class attributes and methods in this documentation, while it actually means the child class that you inherit from `Widget`. For example, we can create a widget called `FirstWidget` whose class attribute `FirstWidget.NAME` is `"Awesome Widget"`. Here, `FirstWidget` is the class you inherit from `Widget` and whose class attributes are assigned.
```python
class FirstWidget(Widget):
    NAME = "Awesome Widget"
```
Note that you should never change the values of class attributes of `Widget`.

#### `Widget.NAME` class attritube
Default:  `""`

#### `Widget.DIALOG` class attritube
Default: `None`

#### `Widget.THREAD` class attritube
Default: False`

#### `Widget.INTERNAL` class attritube
Default: `None`

#### `Widget.INCOMING` class attritube
Default: `None`

#### `Widget.OUTGOING` class attritube
Default: `None`

#### `Widget.SINGLETON` class attritube
Default: False`



`Dialog` class
---


`ANCHOR_REGULAR` class
---

`ANCHOR_SPECIAL` class
---

### `ANCHOR_ALL` class

### `ANCHOR_NONE` class


`BaseField` class
---

### `BooleanField` class

### `LineField` class

### `TextField` class

### `IntegerField` class

### `FloatField` class

### `ChoiceField` class

