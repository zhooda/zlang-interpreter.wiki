# Installing

There are two methods you can use to get z up and running. The first is to download from the releases, which will get you the more 'stable' versions. The second is to build it from the source. We will go over the first method since instructions to build form source are already in the readme!

To get a binary head over to the [releases](https://github.com/zhooda/zlang-interpreter/releases) and download the latest release! A mild disclaimer, things in the language will change. It is still very much alpha software and there will be plenty of breaking changes before a v1.0.0 or even a v0.2.0.

If you have a Mac with Apple Silicon, just download the `darwin/amd64` version which will run under Rosetta, as go currently doesn't let me compile for `darwin/arm64`. Once go 1.16.0 is released I will add `darwin/arm64` binaries along with the rest of them.

Once you've downloaded the archive, you can extract it. Once extracted you should have a file structure that looks like this:

```
bin
└── darwin_amd64
    └── z

1 directory, 1 file
```

You can place the z binary wherever you would like but for now I'll just move it out of the `darwin_amd64` directory into the `bin` directory. I'll be referencing the interpreter as `./bin/z`.

That's it! You have the interpreter now! You can check if it's working by opening up the interactive shell:

```
$ ./bin/z
z 0.1.1 (v0.1.1:0x000096, 2021-02-10)
[go version go1.15.8]

hello zeeshanhooda, type some commands
▷
```