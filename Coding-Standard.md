# Coding Standards: (Python)

## Naming Conventions:
### Variable Name:
For a single word variable, its name would be in **lower case**. It can be written in **lower case with underscores** for multiple word variables.

**Example:**

field 

model_name

for Boolean type variable, it would be started with **“is/has/have”**. (You can use a universal naming convention if it isn't necessary.).


is_initial = True

### Constants Name:
Constants are normally written in all capital letters, with underscores between words, and are specified at the module level.

**Examples**

TOTAL_APPOINTMENT

### Method Name:
The name of the method or function should be written in **lower case**. Variables with several words would be written in **lower case with underscores**.

**Example:**

def my_appointment():

….print("Health Care")

### Package and Module Names:
The name of the package or module should be in lower case and short. In the case of several word variables, it would be written be in **lower case with underscores**.

### Class Name:
The **Upper Case** convention should be used when naming classes.

**Example:**

class MY_DOCTOR:

….name = ’Rani’

### Exception Names:
Because exceptions should be treated as classes, the naming standard for classes applies here. On the other hand, you should name your exceptions with the suffix **"Error."** (if the exception is a real error).

### Indentation:
Use **3 spaces** per indentation level.

**Example:**

if (this_is_doctor and

….that_is_patient):

….check_appointment()

