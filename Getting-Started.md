Welcome! This page is designed for someone who has never used KitnIRC before and wants to get a sense of its general layout and features. It is designed to complement the [example code](https://github.com/ayust/kitnirc/blob/master/example.py) provided within the repository.

## Overall Structure

KitnIRC has two major components:

 * The `Client`, which handles the IRC protocol communications with the server (and can be used on its own if you just want a wrapper around IRC commands and messages).
 * The `Controller`, which provides a system for building independent modules that can interact with the IRC server.