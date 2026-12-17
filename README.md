*This project has been created as part of the 42 curriculum by bkaras-g.*

# get_next_line

## Description

`get_next_line` is a C function that returns the next line of a file each time it is called. It works with any buffer size, and never reads the whole file at once.

```c
char	*get_next_line(int fd);
```

It returns the line with its final `\n`, or `NULL` at the end of the file or after an error. The caller frees the line.

**How it works:** the function reads `BUFFER_SIZE` bytes at a time and adds them to a static variable, until it finds a `\n`. It returns everything up to that character, and keeps the rest for the next call.

**Bonus:** `get_next_line_bonus.c` can read several files in turn without losing its place in any of them. It keeps one static string per file descriptor.

## Instructions

There is no `Makefile`: compile the files with your own program, and choose the buffer size.

```bash
git clone https://github.com/Komorebi-32/get_next_line.git
cd get_next_line
```

```c
#include "get_next_line.h"

int	main(void)
{
	char	*line;

	while ((line = get_next_line(0)))
	{
		printf("> %s", line);
		free(line);
	}
	return (0);
}
```

```console
$ cc -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c -o demo
$ printf 'first\nsecond\n' | ./demo
> first
> second
```

`get_next_line_commented.c` explains the code step by step.

## Resources

- [`read` manual page](https://man7.org/linux/man-pages/man2/read.2.html)
- [Static variables in C](https://en.cppreference.com/w/c/language/storage_duration)
- [Subject](GNL.fr.subject.pdf) (PDF, in French)

### How AI was used

- AI was used as a teaching assistant. Apart from some rare boilerplate, the code was not generated with AI.
- This README was drafted with Claude (Anthropic) from the source code and the subject.

## License

My code is under the [GPL-3.0](LICENSE) license. The test files in `gnlTester_files` come from a tester written by another student.
