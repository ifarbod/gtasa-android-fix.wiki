This document attempts to explain the basic styles and patterns that are used in the CtNorth's codebase. New code should try to conform to these standards so that it is as easy to maintain as existing code. Of course every rule has an exception, but it's important to know the rules nonetheless!

This is particularly directed at people new to the CtNorth's codebase, who are in the process of getting their code reviewed. Before getting a review, please read over this document and make sure your code conforms to the recommendations here.

# C++
## Indentation

#### Use spaces, not tabs. Tabs should only appear in files that require them for semantic meaning, like Makefiles.

#### The indent size is 4 spaces.

##### Right:
```cpp
int main()
{
    return 0;
}

void AnotherFunction(int)
{
    return;
}
```

##### Wrong:
```cpp
int main()
{
  return 0;
}

void AnotherFunction(int)
{
        return;
}
```

#### Use Windows-style line breaks ('\r\n' / CR LF), not Unix ('\n' / LF)

#### Keep line's lengths to 120 characters or less.
* ClangFormat's `ColumnLimit` can actually assist you on this.

#### Don't indent content within `namespace` blocks.

##### Right:
```cpp
namespace AppMain::Test
{

class Foo
{

};

struct Bar
{

};

namespace AnotherOne
{

class TType;

}

}
```

##### Wrong:
```cpp
namespace AppMain::Test
{
    class Foo
    {

    };

    struct Bar
    {

    };

    namespace AnotherOne
    {
        class TType;
    }
}
```

#### Always indent case labels, case statements must be indented too.

##### Right:
```cpp
switch (condition)
{
    case fooCondition:
    case barCondition:
        i++;
        break;
    default:
        i--;
}
```

##### Wrong:
```cpp
switch (condition)
{
case fooCondition:
case barCondition:
{
    i++;
    break;
}
default:
    i--;
}
```

#### Do not place spaces around unary operators.

##### Right:
```cpp
i++;
```

##### Wrong:
```cpp
i ++;
```

#### *Do* place spaces around binary and ternary operators.

##### Right:
```cpp
y = m * x + b;
f(a, b);
c = a | b;
return condition ? 1 : 0;
```

##### Wrong:
```cpp
y=m*x+b;
f(a,b);
c = a|b;
return condition ? 1:0;
```

#### Place spaces around the colon in a range-based for loop.

##### Right:
```cpp
Vector<PluginModuleInfo> plugins;
for (auto& plugin : plugins)
    RegisterPlugin(plugin);
```

##### Wrong:
```cpp
Vector<PluginModuleInfo> plugins;
for (auto& plugin: plugins)
    RegisterPlugin(plugin);
```

#### Do *NOT* place spaces before comma and semicolon.

##### Right:
```cpp
for (int i = 0; i < 10; ++i)
    DoSomething();

f(a, b);
```

##### Wrong:
```cpp
for (int i = 0 ; i < 10 ; ++i)
    DoSomething();

f(a , b) ;
```

#### Place spaces between control statements and their parentheses.

##### Right:
```cpp
if (condition)
    DoIt();
```

##### Wrong:
```cpp
if(condition)
    DoIt();
```

#### Do not place spaces between a function and its parentheses, or between a parenthesis and its content.

##### Right:
```cpp
f(a, b);
```

##### Wrong:
```cpp
f (a, b);
f( a, b );
```

#### Each statement should get its own line.

##### Right:
```cpp
x++;
y++;
if (condition)
    DoIt();
```

##### Wrong:
```cpp
x++; y++;
if (condition) DoIt();
```






# C#
_TODO_

# CtScript
_TODO_

# Lua
_TODO_