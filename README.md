DITA to Word plug-in
====================

A DITA-OT plug-in to generate [Office Open XML (OOXML)](https://en.wikipedia.org/wiki/Office_Open_XML) output from DITA source.

> **About this fork.** The `codex2-fixes` branch is Jarno Elovirta's plug-in as its `master` branch stood at
> commit 7d1c615 (April 2023), with fixes made for the Codex 2 DITA editor. Release 1.4.0 doesn't run on
> DITA-OT 4.4.2; this branch does. See [FORK.md](FORK.md) for what changed. The original is at
> [jelovirt/com.elovirta.ooxml](https://github.com/jelovirt/com.elovirta.ooxml), and like it, this fork is
> under the Apache License 2.0.
>
> To install this branch:
>
> ```shell
> $ dita --install https://github.com/pandersen42/com.elovirta.ooxml/archive/refs/heads/codex2-fixes.zip
> ```

Installation
------------

Standard DITA-OT plug-in installation, see [DITA-OT documentation](http://www.dita-ot.org/2.5/dev_ref/plugins-installing.html).
Only latests stable version of DITA-OT is supported, but older version may work.

```shell
$ dita --install com.elovirta.ooxml
```

For older versions of DITA-OT that do not support plug-in registry:

```shell
$ dita -install https://github.com/jelovirt/com.elovirta.ooxml/archive/1.4.0.zip
```

Running
-------

Use the `docx` transtype to create DOCX output.

```shell
$ dita -i guide.ditamap -f docx
```

See [documentation](https://github.com/jelovirt/com.elovirta.ooxml/wiki) for more information.

Donating
--------

Support this project and others by [@jelovirt](https://github.com/jelovirt) via [Paypal](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=jarno%40elovirta%2ecom&lc=FI&item_name=Support%20Open%20Source%20work&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donate_LG%2egif%3aNonHosted).

License
-------

The DITA to Word plug-in is released under the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0)
