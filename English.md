# Firebird Database Converter (fbconverter)

*English translation of [Tominaga’s original Japanese article](https://github.com/tomneko/fbconverter/wiki/Japanese). This page covers fbconverter v1. For the current generation, see the [v2.0.0 English guide](https://github.com/tomneko/fbconverter/wiki/English-v2).*

![The fbconverter v1 main window](https://ht-deko.com/dk_pic/fbc_01.png)

It does what it says on the tin. It converts one Firebird database into another. For example…

- I want to convert an `SJIS_0208` database to `UNICODE_FSS` or UTF-8!
- (Truth be told, I’ve been using it with the charset still set to `NONE`…)
- While I’m upgrading the Firebird server, I want to bump the ODS version too!
- While I’m making a backup, I might as well run a sweep and shrink the file!

That’s where it comes in handy. It’s open source under the MIT License, it compiles with Delphi XE4 or later, and ready-to-run binaries are available.

## What you need to run Firebird Database Converter

If you want to do everything locally, you’ll need to install a Firebird server. If the server is remote, you don’t need to install anything extra to convert the database to a remote or local destination.

These clients are included for the source and destination:

- Firebird 1.0 client
- Firebird 1.5 client
- Firebird 2.0 client
- Firebird 2.1 client
- Firebird 2.5 client

These Embedded servers are also included for the destination:

- Firebird Embedded Server 1.5
- Firebird Embedded Server 2.0
- Firebird Embedded Server 2.1
- Firebird Embedded Server 2.5

In other words, you can convert to any of the listed versions. Of course, going from a newer version to an older one doesn’t always work.

## What you need to build it

To build it yourself, you’ll need:

- Embarcadero Delphi XE4 or later
- ZeosDBO 7.1.2
- AsyncCalls 2.99

ZeosDBO is a database connectivity component derived from `TDataSet` ([overview, in Japanese](http://ht-deko.com/delphiforum/?vasthtmlaction=viewtopic&t=1263.0)). Think of it as something like FireDAC. AsyncCalls is a multithreading library.

I use IBX a lot, but there’s no IBX in Firebird Database Converter. It can’t bridge the differences between the Firebird and InterBase APIs and SQL dialects. For plain database access, renaming the client library is enough to get it working (you’re just sending SQL, after all). As I mentioned in my notes on IBConsole, though, IBX isn’t a good fit for anything a little more involved in Firebird. I would have used it if I could. It would have saved me some code.

FireDAC was an option, but Delphi Professional users wouldn’t be able to build it, so we went with ZeosDBO… Oh, did I forget to mention I had a hand in developing Firebird Database Converter? (^^;A

To localize the program into Japanese, all you need to translate is the form file `frmuMain.dfm` and the string constants in `uFBConvConsts.pas`. The same goes for any other language, of course.

## Damn you, Zeos!

We settled on ZeosDBO early on. Apparently it could spit out metadata, so it looked like we’d be able to pull everything we needed for the conversion out of the database… Or so I thought.

Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos!

When I heard it could retrieve metadata, I pictured something like `IBExtract` in IBX. I could barely get anything useful out of it. There was no way I was going to build conversion metadata from that.

Well, I was stuck, so I wrote `uFBExtract`. (^^;A

As you’ll see if you look at the source, the only thing `uFBExtract` pinched from `IBExtract` was the name. The internals are almost completely different. For one thing, `IBExtract` is meant to be used inside IBX, and it can’t correctly retrieve Firebird-specific types such as `BIGINT`. I say “I wrote `uFBExtract`” as if it were nothing, but it took going through a number of Firebird databases with different ODS versions to get there… It gets pretty hairy.

Once I had most of the metadata coming out, I noticed something odd.

- Why is the text coming out garbled after conversion?
- Why does conversion slow to a crawl when there’s a BLOB?

Here we go again…

Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos! Damn you, Zeos!

I’d actually [already posted about this on the Delphi Forum](http://ht-deko.com/delphiforum/?vasthtmlaction=viewtopic&t=1264.0). Hayashi, whom you may know from the Firebird Japan Users Group or from books on Firebird, reported several of these problems to the Zeos bug tracker and supplied patches.

- [#111 Firebird Blob Sub Type](https://sourceforge.net/p/zeoslib/tickets/111/)<br>
  BLOB subtype `-1` causes an error.
- [#114 Truncate system field value with multibyte character set on Firebird](https://sourceforge.net/p/zeoslib/tickets/114/)<br>
  With a multibyte charset, field names can get cut off when read from system tables.
- [#115 Firebird SJIS_0208 is set to EUC](https://sourceforge.net/p/zeoslib/tickets/115/)<br>
  Shift_JIS (`SJIS_0208`) somehow gets converted as EUC_JP. Something to do with Lazarus or FPC support, perhaps?

The killer was [the `TRIM()` issue](http://zeoslib.sourceforge.net/viewtopic.php?t=19875). As plenty of users had pointed out, Zeos lets you select Firebird 1.0 or 1.5, but versions newer than 7.1.2 throw errors all over the place against those servers. Zeos calls `TRIM()` when it reads from system tables, and the built-in function only arrived in Firebird 2.0.x. Before that, it was a UDF.

Zeos 7.1.2 had bugs, and 7.1.3 and later had one we couldn’t work around (a feature, if you like). So for Firebird Database Converter we went with a patched 7.1.2. Zeos is LGPL, so the modified Zeos source is available too. I haven’t kept up with the newer releases… I wonder if it works properly now?

A complete aside. It feels like Zeos does one round of character encoding conversion too many. With database middleware, you’d normally specify the server encoding and the client encoding, right? Zeos seems to slip another conversion in there. That EUC_JP conversion logic, for instance. Why would you need it in the first place? I wonder if someone tacked on another conversion step to force a fix for garbled text.

If you’re going to try Zeos, watch out for `ClientCodepage` (the client encoding) and `ControlsCodePage` (the GUI encoding). You might look at the Firebird Database Converter source and think, “What on earth are those charset settings doing?” In practice, that’s what it takes to keep the text from coming out garbled. (lol)

## How to use it (source settings)

Right, on to using Firebird Database Converter. Let’s start with the source settings.

![Source database settings](https://ht-deko.com/dk_pic/fbc_02.png)

1. The client version used to connect to the source Firebird server.
2. The source server’s hostname. For a local conversion, use `localhost` or `127.0.0.1`.
3. The source server’s port. Use `3050` if you haven’t changed it.
4. The source database filename. If the server is remote, enter the path as seen from the server. For a local file, you can drag and drop it from Explorer.
5. Opens a file picker for a local source database.
6. The user name for the source server. `SYSDBA` is usually fine.
7. The source server password. On Windows it defaults to `masterkey`, but on a Linux server it may be different.
8. Tests the connection to the source server.<br>
   ![Client and server version mismatch dialog](https://ht-deko.com/dk_pic/fbc_03.png)<br>
   If the server version differs from the client version you chose in step 1, this dialog appears. Click **Yes** to change the client version to match the source server.
9. The source database’s character set. Leave it as it is if you don’t know.
10. Detects the source database’s character set and updates field 9.
11. Displays information about the source database, including the ODS (On-Disk Structure) number.<br>
    ![Source database information dialog](https://ht-deko.com/dk_pic/fbc_04.png)

## How to use it (destination settings)

Next up are the destination settings.

![Destination database settings](https://ht-deko.com/dk_pic/fbc_05.png)

1. The client version used to connect to the destination Firebird server. You can also use one of the bundled Firebird Embedded servers as the destination.
2. The destination server’s hostname. For a local conversion, use `localhost` or `127.0.0.1`.
3. The destination server’s port. Use `3050` if you haven’t changed it.
4. The destination database filename. If the server is remote, enter the path as seen from the server.
5. Opens a dialog to choose where to save a local destination database and what to call it.
6. The user name for the destination server. `SYSDBA` is usually fine.
7. The destination server password. On Windows it defaults to `masterkey`, but on a Linux server it may be different.
8. Tests the connection to the destination server.<br>
   ![Client and server version mismatch dialog](https://ht-deko.com/dk_pic/fbc_03.png)<br>
   If the server version differs from the client version you chose in step 1, this dialog appears. Click **Yes** to change the client version to match the destination server.
9. The destination database’s character set. A Unicode charset (`UNICODE_FSS` or `UTF8`) is selected by default.

## How to use it (conversion options)

- **Create empty database**<br>
  Creates an empty database.
- **Metadata Only**<br>
  Generates metadata only. The metadata is a series of SQL statements that can, in principle, reconstruct the database, contents and all.
- **Verbose mode**<br>
  Shows conversion progress.
- **Strict check**<br>
  This checkbox controls `RelaxedAliasChecking` in `firebird.conf`. For what that setting does, see [Hayashi’s blog post](http://blog.tomnekosoft.com/tomnekosoft.php?itemid=678).
- **Conversion from Integer to BigInt**<br>
  Replaces `INTEGER` (32-bit) columns with `BIGINT` (64-bit) columns before converting.

## Configuration file

You can change how Firebird Database Converter behaves by editing `fbconverter.ini`.

| Setting | Description | Default |
| --- | --- | --- |
| `DEFAULT_CHARSET` | The default character set for the source database. | `SJIS_0208` |
| `MAX_ERROR_LINE` | Maximum number of lines shown for an error from the Firebird server. This keeps very long SQL statements in errors from filling up the log. | `5` |
| `POST_DATA_SPLIT_SIZE` | Number of records per batch when migrating table data. In multithreaded mode this is automatically divided by the number of threads. The minimum is `100`. | `1000` |
| `USE_MULTI_THREAD` | Enable (`1`) or disable (`0`) multithreading. | `1` |
| `NUMBER_OF_IMPORT_THREAD` | Number of threads to use when multithreading is enabled. The minimum is `2` and the maximum is `POST_DATA_SPLIT_SIZE / 2`. | `4` |
| `WORK_DIR` | Working directory used in verbose mode. The metadata corresponding to the conversion is saved here. | `%USERPROFILE%\AppData\Roaming\Firebird Converter` |

## A few things to watch out for

### Should the client and server versions match?

I’d match them unless there’s a particular reason not to. A client newer than the server probably won’t give you much trouble, but Firebird Database Converter uses the bundled clients, so I don’t see what you gain by going out of your way to pick a different version… Do you?

### Can I convert a database while someone is using it?

Yes. Firebird Database Converter isn’t doing a straight copy of the database file. The conversion can put a load on the server, though, so if possible I’d do it when nobody is connected. If you’re working locally, of course, that’s a different story.

### Why did my `VARCHAR` size change?

When you change character sets during conversion, the declared number of characters in a `VARCHAR` can change because of how Firebird handles character lengths. Otherwise you could lose existing data or find that strings no longer fit when you put the new database into service. You might end up with a rather odd-looking length. If the column isn’t part of a key, you can resize it with `ALTER TABLE … ALTER`.

Firebird stores the maximum number of bytes per character for each charset in `RDB$CHARACTER_SETS.RDB$BYTES_PER_CHARACTER`. Firebird Database Converter uses the values for the source and destination charsets to calculate the new `VARCHAR` size. If the result exceeds the limit, it uses `32765`.

### What happens if the database charset is `NONE`?

`NONE` is treated as `SJIS_0208`. If the data was written using another character set, specify that charset explicitly.

`SJIS_0208` is hard-coded in the source because Windows ANSI code pages don’t map one-to-one to the charsets that Firebird supports. For English-speaking users, I’d probably make `WIN1252` the fallback for `NONE`, but once you start trying to cover every country and region…

### Why did conversion only work with **Strict check** turned off?

It means the syntax of a view, stored procedure, or trigger doesn’t conform to Firebird 2.0 or later. On the Firebird server you’ll actually be running, you have two choices.

- Update your views, stored procedures, and triggers to follow Firebird 2.0 or later syntax.
- Set `RelaxedAliasChecking` to `1` in the production server’s `firebird.conf` to run in a mode compatible with Firebird 1.5.x and earlier.

I recommend the first. The second leaves the underlying problem in place.

### About multithreading

I actually saw errors a few times while testing on my machine. Even then, clicking **OK** let the conversion finish correctly. It still leaves me wondering…

- Am I really using AsyncCalls the right way?
- Come to think of it, is Zeos even thread-safe?

If your conversion is going to take hours, I’d turn multithreading off. Multithreading seemed faster overall in my tests, but we’re hardly talking twice as fast. If you have a relatively small Firebird database, you might want to try that one first… Although if it’s too small, it won’t tell you much about multithreading. (^^;A
