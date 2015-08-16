
=====================================================
Available Commands for OneBot at irc.what-network.net
=====================================================

.. contents::

onebot.plugins.lastfm
=====================

compare
-------

Gets the tasteometer for the user and the target

    ``.compare <other_user>``


ignoreme
--------

Sets that the user wants to be excluded from .compare

    ``.ignoreme``


np
--

Show currently playing track

    ``.np [<user>]``


setuser
-------

Sets the lastfm username of the user

    ``.setuser <lastfmnick>``


unignoreme
----------

Sets that the user wants to be included again in .compare

    ``.unignoreme``

irc3.plugins.command
====================

help
----

Show help

    ``.help [<cmd>]``


ping
----

ping/pong

    ``.ping``

*Require admin permission.*
*Only available in private.*





irc3.plugins.uptime
===================

uptime
------

Show uptimes

    ``.uptime``

*Require view permission.*

onebot.plugins.botui
====================

join
----


Join - Command the bot to join a channel.
    ``.join <channel> [<password>]``

*Require operator permission.*

mode
----


Mode - Set user mode for the bot.

    ``.mode <mode cmd>``

*Require operator permission.*

msg
---


Msg - Send a message

    ``.msg <target> <message>...``

*Require admin permission.*

nick
----


Nick - Change nickname of the bot
    ``.nick <nick>``

*Require admin permission.*

part
----


Part - Command the bot to leave a channel
    ``.part [<channel>]``

*Require operator permission.*

quit
----


Quit - Shutdown the bot
    ``.quit [<reason>]``

*Require admin permission.*

quote
-----

Send a raw string to the ircd

    ``.quote <string>...``

*Require admin permission.*

restart
-------

Quit the IRC bot with an error code to signal restart

    ``.restart [<reason>...]``

*Require admin permission.*