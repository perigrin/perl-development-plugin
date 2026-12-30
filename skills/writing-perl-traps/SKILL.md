---
name: writing-perl-traps
description: What not to write in Perl, on every version from 5.36 to 5.44. Covers $a and $b, return undef, return sort, eval, captures, aliased $_, state, open and the shell. Every writing-perl skill includes it. Use before you write or review Perl code
---

# perl-development:writing-perl-traps

Perl accepts all of the code in this skill. Most of it gives a wrong answer and
no error. Read the full list before you write code.

The wrong answers here are the same on Perl 5.36, 5.38, 5.40, 5.42 and 5.44.

## Variables

### Do not name a variable `$a` or `$b`

`sort` puts the two values that it compares in the package variables `$a` and
`$b`. So do `reduce`, `pairmap` and others in `List::Util`. A lexical `$a` or
`$b` hides them, and this includes the parameters of a signature.

```perl
# Wrong: the block compares the parameters. No error, no warning, no sort.
sub meet ($a, $b) { my @deepest = sort { depth($b) <=> depth($a) } @stamps; ... }

# Right
sub meet ($left, $right) { my @deepest = sort { depth($b) <=> depth($a) } @stamps; ... }
```

Use `$a` and `$b` only in the block of `sort` or of a function that sets them.
Do not declare them there.

### Do not put a condition on `my`

```perl
my $x = 1 if $set;            # Wrong: $x can keep its value from the last call
my $x = $set ? 1 : undef;     # Right
```

### Do not change `$_` in `map` or `grep`

`$_` is the element itself, so a change to it changes the original list.

```perl
my @names = map { s/\.txt$//; $_ } @files;   # Wrong: also changes @files
my @names = map { s/\.txt$//r } @files;      # Right: /r returns a copy
```

### Name the variable of a loop

`while (<$fh>)` writes to the global `$_`, and does not restore it. Inside
`for (@list)`, it erases the elements of `@list`.

```perl
while (my $line = <$fh>) { ... }
for my $item (@list) { ... }
```

Do not read a file with `for my $line (<$fh>)`. It reads the full file into
memory first.

### Do not keep the data of an object in `state`

A `state` variable belongs to the sub. All objects of the class share it, so the
second object gets the answer of the first. Use a field.

### Do not give a parameter its default with `=`

`=` applies only when the argument is missing. A caller that passes `undef` gets
`undef`. Use `//=`, which applies to the two cases:

```perl
sub connect_to ($host, $timeout = 30)   { ... }   # Wrong: connect_to($h, undef) has no timeout
sub connect_to ($host, $timeout //= 30) { ... }   # Right
```

Use `=` only when `undef` is a value that the caller can mean. `||=` also
replaces `0` and the empty string, so it is seldom right.

`//=` in a signature needs 5.38. On 5.36, set the default in the body:

```perl
sub connect_to ($host, $timeout = undef) {
    $timeout //= 30;
    ...
}
```

### Do not call a `my sub` by its name inside itself

The name does not exist until the definition ends, so the call dies. Use
`__SUB__`:

```perl
my sub factorial ($n) { return $n < 2 ? 1 : $n * __SUB__->($n - 1) }
```

### Use `local` to change a punctuation variable

`$/ = undef` changes how all later code reads files. Write `local $/;` in the
smallest block that needs it.

## Return Values and Errors

### Do not write `return undef`

In list context, `return undef` returns a list of one element, which is true.
A bare `return` is correct in the two contexts.

```perl
return undef;    # Wrong: if (my @found = find()) is true
return;          # Right
```

**Caution:** In the list of a hash, a sub that returns nothing moves the values
that follow it. Write `name => scalar(find_name())`.

### Do not write `return sort`

In scalar context, `sort` returns no useful value. Put the result in an array
first. The caller can then get the list, or its count.

```perl
my @sorted = sort { $a <=> $b } @numbers;
return @sorted;
```

### Do not use `eval { }` and `$@` to catch an error

`try` and `catch` are keywords of Perl. Use them. A `return` in an `eval` block
leaves only the block. A `return` in a `try` block returns from the sub.

```perl
try { return load($path) }
catch ($e) { die "Cannot load $path: $e" }
```

On 5.40 and later, `use VERSION` enables them. On 5.36 and 5.38, add
`use experimental 'try';`.

Do not add `Try::Tiny` or `TryCatch` for this. In code that already uses
`Try::Tiny`, remember that a `return` in its `try` block leaves only the block.

Code that must also run on a perl older than 5.34 cannot use the keywords. For
that code, see "Errors" in `perl-development:writing-perl-toolchain`.

### Do not use string `eval`

It hides errors until run time, and it can run the input of a user. To load a
module by name, use `Module::Runtime` or `Module::Load`.

### Do not ignore the result of `open`, `close` or `rename`

`open` does not die. Without a check, the program reads an empty file.

```perl
open my $fh, '<:encoding(UTF-8)', $path or die "Cannot open $path: $!";
```

- Use the form with three arguments.
- Write the encoding. Without it, `length` counts bytes and not characters.
- Check `close` on a file that you wrote. A full disk can show only there. A lexical
  handle that you only read closes itself, so do not write a `close` for it.
- Do not test a file with `-e` or `-r` before you open it. The file can change
  between the two. Open it, and read `$!` if that fails.

### Do not use `die` for a mistake of the caller

`die` gives the line in your module. `croak`, from `Carp`, gives the line of the
code that called it. Use `croak` for a bad argument, and `die` for a failure of your
own code.

### Do not forget that `fork` can fail

`fork` returns `undef` when it fails, and `0` in the child. The two are false, so a
parent whose `fork` failed can run the code of the child. Write
`my $pid = fork // die "Cannot fork: $!";`.

## Strings, Numbers and Regexes

- **Do not use `sleep` for less than a second.** It drops the fraction, so
  `sleep 0.5` does not wait. Use `Time::HiRes::sleep(0.5)`.
- **Do not read `$1` before you know that the match succeeded.** After a match
  that fails, `$1` keeps the value of an earlier match. Write
  `if ($line =~ /id=([0-9]+)/) { ... $1 ... }`, or
  `my ($id) = $line =~ /id=([0-9]+)/;`.
- **Do not use `\d` to validate a number.** It matches the digits of all
  scripts, but perl calculates only with `0` to `9`. Use `[0-9]`, or `/a`.
- **Do not use `^` and `$` to validate a full string.** `$` also matches before
  a newline at the end. Use `\A` and `\z`.
- **Do not sort numbers with a bare `sort`.** It compares strings, and gives
  `1 10 100 9`. Use `sort { $a <=> $b } @numbers`.
- **Do not use `||` for a default.** It replaces `0` and the empty string too.
  Use `//`.
- **Do not use `length(@list)` to count.** It gives the length of the count.
  Use `scalar(@list)`.
- **Do not give `split` a string.** It is a pattern, so `split '|', $line`
  splits between all characters. Use `split /\|/, $line`.

## Outside Perl

- **Do not put a variable in a shell command.** Use the list form:
  `system('tar', 'xf', $file)`. The list form does not start a shell.
- **Do not start a program for something that a module does.** Look in the core
  modules first (`corelist -a <Module>`), then in the dependencies of the
  project, then on CPAN.
- **Do not put a variable in an SQL string.** Use placeholders:
  `$dbh->do('DELETE FROM jobs WHERE id = ?', undef, $id)`.

## Modules

- **Do not turn off `strict` or `warnings` for a file.** Name the one category,
  in the smallest block that needs it: `no warnings 'redefine';`.
- **Do not export with `@EXPORT`.** Use `@EXPORT_OK`, so that the caller chooses.
- **Do not end a file with `1;` on 5.38 and later.** `use v5.38` makes the file
  return true. On 5.36 and earlier, `1;` is necessary.

## Check the Code

`perlcritic` finds many of these. Its default severity finds only some of them,
so name the policies in `.perlcriticrc`:

| Trap | Policy |
|---|---|
| `$a`, `$b` | `Community::DollarAB` (in `Perl::Critic::Community`) |
| `my ... if` | `Variables::ProhibitConditionalDeclarations` |
| Changed `$_` | `ControlStructures::ProhibitMutatingListFunctions` |
| `return undef` | `Subroutines::ProhibitExplicitReturnUndef` |
| `return sort` | `Subroutines::ProhibitReturnSort` |
| String `eval` | `BuiltinFunctions::ProhibitStringyEval` |
| `$1` after a failed match | `RegularExpressions::ProhibitCaptureWithoutTest` |
| Unchecked `open` | `InputOutput::RequireCheckedSyscalls` |
| `open` with two arguments | `InputOutput::ProhibitTwoArgOpen` |
| `for (<$fh>)` | `InputOutput::ProhibitReadlineInForLoop` |
| `split` with a string | `BuiltinFunctions::ProhibitStringySplit` |
| `$/` without `local` | `Variables::RequireLocalizedPunctuationVars` |
| `no warnings` | `TestingAndDebugging::ProhibitNoWarnings` |
| `@EXPORT` | `Modules::ProhibitAutomaticExportation` |
