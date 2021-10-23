### How to read this page

There are several (not right now) categories separated by horizontal lines, like "Threading".
You can navigate between them with the sidebar (at the bottom on mobile). You can also use control+F to search for a
specific function.

Each documented function follows a template (similar to the JavaDoc):

> #### `function_name(mentadory_argument, not_mendatory_argument="default value for not_mendatory_argument")`
> 
> This is the description. the function described is called "function_name" and has two argument: one is mendatory, the
> other one is not because it has a default value. The default value is a text (because there are double quotes).
> 
> Below, there is a summary for important things concerning the function, like a more precize description for each argument,
> what it returns, and what errors it might throw.
> 
> **Arguments:**
> - `mentadory_argument`: this is an argument you cannot omit
> - `not_mendatory_argument`: if you don't specify this one, it will fall back to `"default value for not_mendatory_argument"`
> 
> **Returns:** A random number between 1 and 10 (for example)

***

### Threading

See also: (TODO: link to the page talking about threading)

#### `init_thread_group(name, threadNb=-1)`

Creates a thread group with a maximum of `threadNb` threads running at once. You should use this when you want to create
a lot of threads because a lot of threads running at once is generally bad for performance, and because creating a new
thread is somewhat a heavy task.

If your tasks are short, and there are not too much, it can be a good idea to set -1 as maximum thread number. This way,
there is no concurrent thread limit, but the threads are reused, so it will be faster than recreating them each time.

**Arguments:**
- `name`: the name of the thread group, that you will be able to use when creating a new thread (`thread in "the name" ...`)
- `threadNb`: the maximum concurrent threads for this group, -1 for no limit

**Returns:** `None`
