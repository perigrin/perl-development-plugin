---
name: using-nytprof
description: |
  Profile and diagnose slow code with Devel::NYTProf, then analyze the
  report to find the hotspot and propose a fix. Run the Perl entry point of the
  page (usually a .pl script) under -d:NYTProf to generate a profile.
  Render it with nytprofhtml, read the flame graph and per-line costs,
  and measure the real-world saving. Use when a user reports that a
  script is slow, asks "why is this page slow" for a Perl CGI or PSGI
  app, says "profile X" or "where is the time going", mentions NYTProf
  or a flame graph, or wants a performance hotspot in the repo
  analyzed. Always deletes the profile artifacts when done.
---

# Performance Profiling — NYTProf Skill

Perl code almost always has a script, CGI, or PSGI entry point that processes
data. The code that it calls can be slow in many locations.
[Devel::NYTProf](https://metacpan.org/pod/Devel::NYTProf) profiles the full run,
so that you can see the hotspots.

The workflow is: generate the profile → render it → find the hotspot → fix it →
profile again to confirm.

## ⚠️ Security — artifacts embed full source

**Warning:** The `nytprof.out` file **and** the generated HTML report contain the
full source of each file that the run used. Treat them as sensitive:

- Write them to a path that only privileged users can read. `/tmp` on a
  development machine is acceptable. Never use a docroot that the web can access.
- **Delete each artifact when you are done.** See
  [Clean up](#7-clean-up-always). Do not leave `nytprof.out` or the
  `nytprof/` report directory on the machine.

## Prerequisites

- `Devel::NYTProf` is installed, and `nytprofhtml` is in `$PATH`.

## 1. Identify the entry point for the page

Find the Perl command that runs the route that the user asks about:
```
/path/to/script.pl arg1 arg2...
```

## 2. Generate the profile

Select the mode that agrees with the context. The pattern is always the same:

1. Set the `NYTPROF` environment variable to `file=<outfile>`. `file=` gives the
   location of the `.out` file. You will `cd` to that location before you render.
2. Run the entry point under `perl -d:NYTProf`.

To exclude BEGIN, you can use `start=init:file=<outfile>`. This can be useful for
PSGI, where BEGIN usually runs when the service starts and not during a user
request. It can also be useful when you profile individual subroutines in modules.

**Perl/CGI Scripts:**

```bash
NYTPROF=file=/tmp/nytprof.out \
  perl -d:NYTProf /path/to/script.pl arg1 >/tmp/page.out 2>/tmp/page.err
```
For a CGI script, it can be necessary to set CGI variables first, for example REMOTE_USER.
The reason is that you run the script outside of the usual context of the web server.

**Perl Modules/PSGI routes:**

PSGI code is usually in modules, so you profile it almost as you profile Perl
modules. Find the subroutine for the path that the user follows through the
application.

```bash
NYTPROF=start=init:file=/tmp/nytprof.out \
  perl -d:NYTProf -MMy::Module -e 'do_something()' >/tmp/page.out 2>/tmp/page.err
```

**Run script as another user:**

```bash
export NYTPROF=start=init:file=/home/luser/nytprof.out
sudo --preserve-env=NYTPROF -u luser \
  perl -d:NYTProf \
  /path/to/script.pl arg1 >/tmp/page.out 2>/tmp/page.err
```

Make sure that the run was correct:

- The exit code is `0`.
- `/tmp/page.err` is empty, or contains only harmless warnings.
- The `.out` file exists, and is not almost empty.

The captured stdout (`/tmp/page.out`) is the output of the profiled code.

> Use a `file=` path in a directory that the user who runs the code can write to.
> When you run as another user, use the home directory of that user
> (`/home/luser/...`). Do not use `/tmp` or another directory that the user
> possibly cannot write to.

## 3. Render the HTML report

`nytprofhtml` writes an `nytprof/` directory **in the directory where you run
it**. Thus, first `cd` to the location of the `.out` file:

```bash
cd "$(dirname /home/luser/nytprof.out)"        # or /tmp
nytprofhtml --file ./nytprof.out --out ./nytprof
ls ./nytprof/index.html
```

If you ran the code as another user, render as that user also, or first `chown`
the `.out` file. The permissions are then correct:
`sudo -u luser nytprofhtml --file /home/luser/nytprof.out --out /home/luser/nytprof`.

If necessary, copy `nytprof/` to a location where it is easy to read. Obey the
[security rule](#️-security--artifacts-embed-full-source).

## 4. Analyze

Open `nytprof/index.html`. The report contains:

- The **flame graph**. The X axis is the time in each call stack, and the Y axis is
  the depth of the call stack. The wide bricks use the most time. Click a brick
  to see the source with the cost of each line (in seconds / fractions).
- The **top-subroutines** and **per-file** tables. They rank by exclusive and
  inclusive time.

For fast triage without a browser, which a script can do, grep the report for a
module that you suspect and add its costs:

```bash
# Which modules show up, and how often
grep -oE "DateTime[A-Za-z:/_]*" nytprof/index.html | sort | uniq -c

# Headline: "Profile of <script> for <wall time>"
grep -oE "Profile of [^<]+for [0-9.]+s" nytprof/index.html | head -1

# Sum per-file load time for a module family (adjust the regex)
perl -0777 -ne 'my $t=0; while(/<tr[^>]*>(.*?)<\/tr>/sg){my $r=$1; next unless $r=~m{DateTime[\w/]*\.pm</a>}; my @c=($r=~/<td[^>]*>(.*?)<\/td>/sg); s/<[^>]+>//g for @c; for my $c (@c){ if($c=~/([0-9.]+)(ms|µs|s)$/){my($n,$u)=($1,$2); $n*=1000 if $u eq "s"; $n/=1000 if $u eq "µs"; $t+=$n; last}}} printf "summed: %.1f ms\n",$t' nytprof/index.html
```

**The profiler makes all times larger** (often 5–20×), so treat absolute times as
*relative*. To find the real-world saving when you remove a module or load it
lazily, measure the load cost directly, without the profiler:

```bash
./3rdparty/bin/perl -e 'use Time::HiRes qw(time); my $s=time; require DateTime; require DateTime::Format::ISO8601; printf "%.1f ms\n",(time-$s)*1000;'
```

If the cause is a module load, compare it with a lightweight replacement.
Sometimes you need only one or two subroutines from a heavyweight module. Often
there are alternatives on the CPAN that do what you need. In the example above,
find out what the code uses from DateTime. If strftime from POSIX does all of it,
you probably do not need to load DateTime. This is true even if you must write a
little more code.

## 5. Common culprits → fixes

- **Expensive module loaded at compile time.** There is a `use Heavy::Module ();`
  at the top of a module that runs in the render/daemon path. To fix this,
  replace it with a lightweight equivalent, or `require` it lazily in
  the one sub that needs it.
- **Data fetched synchronously that can be fetched asynchronously.**
  For example, a slow database query blocks the load. Use coroutines or a fork,
  so that the code can do other work during the slow operation.
  A second example is a template that enumerates data with synchronous logic. The
  UI of the CGI/PSGI script can make asynchronous API calls in JS as an alternative.
- **Repeated work** that should be in a cache. The cache can be a file, or memory
  with memoization.

After a fix, do these steps:

1. **Profile again in the same way.**
2. Confirm that the hotspot is gone. Grep the new report: it should not contain
   the module.
3. Confirm the result with the load-time measurement that does not use the profiler.

## 6. Clean up (always)

The profile artifacts contain source code. Remove them when you are done:

```bash
rm -f /tmp/nytprof.out /tmp/page.out /tmp/page.err
rm -rf /tmp/nytprof
# realistic mode:
rm -rf /home/cptest/nytprof.out /home/cptest/nytprof
```

If you copied the report to another location to read it, delete that copy also.

## Troubleshooting

- **`nytprofhtml: command not found`**: It is not on `PATH`. This often occurs if
  perlbrew installed perl. Make sure that the PERLBREW_HOME variable is set and
  points to the correct location.
- **Empty / tiny `nytprof.out`**: The process stopped before it wrote the profile.
  Read `/tmp/page.err`. Make sure that the entry point and argument are correct,
  and that the `REMOTE_USER` / `sudo -u` user exists.
- **Permission denied rendering**: The user who ran the code owns the `.out` file.
  Render as that user (`sudo -u`), or first `chown` the file. Make sure that the
  user could write to the `file=` path.
- **`Ignoring '#line ...' directive` warnings from nytprofhtml**: These are
  harmless. Template.pm compiles templates with `#line` markers that do not map
  back exactly. The report is still valid.
- **Times look implausibly large**: This is the overhead of the profiler. For real
  numbers, use the direct measurement with `Time::HiRes`.
