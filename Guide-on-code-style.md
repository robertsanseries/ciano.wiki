# Code Style

The purpose of this guide is to provide clean and accurate instructions on writing good code across all elementary projects. This guideline is to be followed on every file, in order to keep our code consistent and readable. We are also inheriting some of the GNOME's Vala guidelines to keep our code consistent with other Vala programs.

If the guidelines here proposed are followed, newcomers to elementary development will be more easily able to join the development and understand code. Besides, it'll make it easier for all developers to work on applications that they don't usually work on, because the code will be consistent. Finally, as Guido Van Rossum said - "Code is much more often read than written", so having nicely written code is crucial.

## Whitespace

There is no trailing whitespace at the end of a line, whether it's empty or not. There is also no empty line after declaring a function:

```
1 public string get_text () {
2    string text = search_entry.get_text ();
3    return text;
4 }
```

White space comes before opening parentheses:

```
1 public string get_text () {}
2 if (a == 5) return 4;
3 for (i = 0; i < maximum; i++) {}
4 my_function_name ();
5 Object my_instance = new Object ();
```

Whitespace goes in all maths-related code, between numbers and operators.

```
1 c = n * 2 + 4;
```

## Indentation

Vala code is indented using 4 spaces for consistency and readability.

In classes, functions, loops and general flow control, the first parentheses is on the end of the first line ("One True Brace Style"), followed by the indented code, and a line closing the function with a curly bracket:

```
1 public int my_function (int a, string b, long c, int d, int e) {
2    if (a == 5) {
3        b = 3;
4        c += 2;
5        return d;
6   }
7
8    return e;
9 }
```

On conditionals and loops, always use braces even if there's only one line of code:

```
1 if (my_var > 2) {
2    print ("hello\n");
3 }
```

Cuddled else and else if:

```
1 if (a == 4) {
2    b = 1;
3    print ("Yay");
4 } else if (a == 3) {
5    b = 3;
6    print ("Not so good");
7 }
```

If you are checking the same variable more than twice, use switch/case instead of multiple else/if:

```
1 switch (week_day) {
2   case "Monday":
3       message ("Let's work!");
4       break;
5   case "Tuesday":
6   case "Wednesday":
7       message ("What about watching a movie?");
8       break;
9   default:
10       message ("You don't have any recommendation.");
11       break;
12 }
```

## Classes and files

Only having one class per file is recommended.

All files have the same name of the class in them.

Separate code into classes for easier extensibility.

## Comments

Comments are either on the same line as the code or in a special line.

Comments are indented alongside the code, and obvious comments do more harm than good.

```
1 /* User chose number five */
2 if (a == 5) {
3    B = 4;           // Update value of b
4    c = 0;           // No need for c to be positive
5    l = n * 2 + 4;   // Clear l variable
6 }
```

Variable names, class names, function names


```
1 my_variable = 5;     // Variable names
2 MyClass              // Class names
3 my_function_name (); // Type/Function/Method names
4 MY_C     // Constants are all caps with underscores
5 
6 /* For enum members, all uppercase and underscores */
7 enum OperatingSystem { // An enum name is the same as ClassesNames
8    UBUNTU,
9    ELEMENTARY_OS,
10    VERY_LONG_OS_NAME
11 }
```

Also worth referring that there should be no Hungarian notation, and no mix of any kinds of notations.

## Casting

Avoid using as keyword when casting as it might give null as result, which could be easily forgotten to check.

```
1 /* OK */
2 ((Gtk.Entry) widget).max_width_chars
3
4 /* NOT OK as this approach requires a check for null */
5 (widget as Gtk.Entry).max_width_chars
6 Use of '=' in place of 'set'
```

In places or operations where you would otherwise use set , you should make use of = instead.

For example, instead of using

```
1 set_can_focus (false);
```
you should use

```
1 can_focus = false;    
```
## Vala namespaces

Referring to GLib is not necessary. If you want to print something:

```
1 GLib.print ("Hello World");
2 print ("Hello World");
```

Opt for the second one, it's much cleaner.

## Columns per line

Ideally, lines should have no more than 80 characters per line, because this is the default terminal size. However, as an exception, more characters could be added, because most people have wide-enough monitors nowadays. The hard limit is 120 characters.

## GPL Header

```
1 /*
2 * Copyright (c) 2011-2017 Your Organization (https://yourwebsite.com)
3 *
4 * This program is free software; you can redistribute it and/or
5 * modify it under the terms of the GNU General Public
6 * License as published by the Free Software Foundation; either
7 * version 2 of the License, or (at your option) any later version.
7 *
8 * This program is distributed in the hope that it will be useful,
9 * but WITHOUT ANY WARRANTY; without even the implied warranty of
10 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
11 * General Public License for more details.
12 *
13 * You should have received a copy of the GNU General Public
14 * License along with this program; if not, write to the
15 * Free Software Foundation, Inc., 51 Franklin Street, Fifth Floor,
16 * Boston, MA 02110-1301 USA
17 *
18 * Authored by: Author <author@example.com>
19 */
```