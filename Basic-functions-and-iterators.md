## Some interesting title
Some interesting description

***

### Threading

See also: (TODO: link to the page talking about threading)

#### `init_thread_group(name, threadNb=-1)`

Creates a thread group with a maximum of `threadNb` threads running at once. You should use this when you want to create a lot of
threads because a lot of threads running at once is generally bad for performance, and because creating a new thread is somewhat
a heavy task.

If your tasks are short, and there are not too much, it can be a good idea to set -1 as maximum thread number. This way, there is no
concurrent thread limit, but the threads are reused, so it will be faster than recreating them each time.

**Parameters:**
- `name`: the name of the thread group, that you will be able to use when creating a new thread (`thread in "the name" ...`)
- `threadNb`: the maximum concurrent threads for this group, -1 for no limit

**Returns:** `None`

test