# Coding Style
For the most part, we adhere to the [official GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html).

Key points:
* Variables and functions are named in snake case, eg: `var my_variable_name: int`
* Variables and functions which are private and should not be accessed outside of a given script, are named starting with an '_', eg: `func _my_private_function()`
* Named constants are named in macro case, eg: `const MY_CONSTANT_VALUE: int = 42`

# Types
Whenever a variable is declared, its type is always specified, to make the code explicit and easily understandable. If a function returns a value, the return type is always specified in the function signature.

eg: `func my_example_function(my_input_param: String, my_other_input_param: int) -> bool:`

# Scene node referencing
When a scene node needs to be referenced (using `$MyLabel` for example) then it's set to a variable when the owning node is ready. We don't use the `$` syntax in the middle of arbitrary code. We set the variable using the `@onready` annotation. For example:

`@onready`

`var my_label = $MyLabel`

# Function Parameters
If a function parameter could potentially clash or be confused with a member or local variable, it is named to start with the prefix "in_".

eg: `func set_visibility(in_visibility: bool) -> void:`

# Signals
When defining a new signal, it should start with the word "on".

eg: `signal on_session_file_selected(path: String)`

When connecting to a signal, the connected function should start with the word "handle".

eg: `func handle_session_file_selected(path: String)`
