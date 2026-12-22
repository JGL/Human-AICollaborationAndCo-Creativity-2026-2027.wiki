# The class server

Joel's laptop (an M5 Max with 128 GB of memory) can act as a model server for the room.
Use it if your own computer is in lane C, if your battery is dying, or when a task needs a bigger model than yours can hold.

## In a browser (nothing to install)

Open the address on the classroom screen. It looks like `http://192.168.1.20:8088`. From that page you can chat with the
class model, play the session 2 instrument and watch the session 3 explainer.

## From the course scripts

    python tools/use_server.py http://ADDRESS

Every Python script in the course now talks to the class server. To go back to your own machine:

    python tools/use_server.py off

## Three things to know

1. **Only in the room.** It works on the classroom Wi-Fi while Joel's laptop is open. At home, use the browser starters
   (session 8) or a smaller model on your own machine.
2. **Not private.** Your prompts leave your laptop and pass through Joel's. Nothing is stored on purpose, but do not send
   anything you would not say out loud in class. Say in your AI use declaration when you used it.
3. **Shared.** If it is slow, it is busy. Wait, or ask for less.

## What it cannot do

It cannot serve pages on your published portfolio: a page on `github.io` is not allowed to call a laptop on the classroom
network. For a piece that must work on your portfolio for anyone, put the model in the browser (session 8).

## The training queue (session 6)

No Mac with 16 GB and no NVIDIA card? Give Joel your `dataset.jsonl`. He runs it through the queue and hands back a zip with
your adapter, the before-and-after comparison and the facts for your model card. Your model, trained on his electricity.
