# Grok Imagine Downloader

Download all your Grok Imagine images and videos at once, and export every Grok chat, to a folder on your computer.

It's a browser extension, free for [Chrome](https://chromewebstore.google.com/detail/kcmgplmikkcmdekjkfdhkhdkenbhhdmm)
and [Edge](https://microsoftedge.microsoft.com/addons/detail/aefdhhgeppokjkapanjfnegjkoiebhgk). This repository holds its
manual, sample files and [changelog](CHANGELOG.md), not its source code.

![The extension's gallery of saved Grok Imagine images and videos](images/gallery.jpg)

## Download all your Grok Imagine images and videos

1. Add the extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/kcmgplmikkcmdekjkfdhkhdkenbhhdmm)
   or [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/aefdhhgeppokjkapanjfnegjkoiebhgk).
2. Its page opens by itself; later you open it from the toolbar. Press Choose folder and pick a place on your computer, such as
   Pictures. The extension makes a Grok Archive folder there.
3. Your browser asks once for access to grok.com and its two file servers, so the extension can read your library. Then it starts.
4. Leave the tab open until it's done. The newest arrive first, then the older ones, even those you can't scroll back to.

You get the HD version wherever Grok has one, plus the last frame and the images a video was made from. The prompt is saved
with each image and video, so you can make it again, or make it better.

![A saved image with its prompt, size, model and date](images/item.jpg)

- **Run it again whenever you like.** It checks your folder first and saves only what's new or missing.
- **Only certain dates?** Set a date range in the extension's Settings before you sync.
- **Only one video?** You don't need the extension. On grok.com, open Library, press the three dots on the video and choose
  Download. There's no way there to pick several or to download everything (checked on December 22, 2026).

## Export all your Grok chats

The same sync saves every chat, as two files named by date and title. The samples come from a made-up chat.

- **Markdown,** to read and keep: opens in Obsidian, Notion or any text editor. [See a sample](samples/kyoto.md)
- **JSON,** for scripts and other tools: the chat as Grok sends it, with nothing left out. [See a sample](samples/kyoto.json)
- **PDF,** to share: open a chat in the extension and press PDF. [See a sample](samples/kyoto.pdf)

![A saved Grok chat in the extension, with buttons for Markdown and PDF](images/chats.jpg)

Run it again to add new chats and update the ones you've continued. The extension searches the full text of every chat you've
saved, even offline.

Grok has its own export too. On grok.com, open Settings, then Data Controls, and press Export next to Export Account Data:
one download with everything in your account.

## Where the files go

Into a Grok Archive folder in the place you chose. Nothing is uploaded: the files go straight from Grok to your computer. You can
rename the folder, and the extension finds it again. A second account gets a folder next to it, named after its email.

```text
Grok Archive/
├── videos/       your videos
├── images/       images, last frames and source images
├── chats/        your Grok chats
├── prompts.csv   every prompt, for a spreadsheet
└── prompts.md    every prompt, to read
```

## Free and Pro

|  | Free | Pro |
| --- | --- | --- |
| Images and videos | 1,000 a day | No daily limit |
| Chats | 100 a day | No daily limit |
| HD, prompts, gallery and search | Yes | Yes |
| Automatic sync | No | Yes |
| Collections and ZIP export | No | Yes |
| Several Grok accounts, each with its own folder, gallery and chats | Yes | Yes |
| Price | $0 | $9.99, once |

If you have more than Free saves in a day, run it again tomorrow: it goes on with the next ones. The day resets at 00:00 UTC.

[Pro is sold on Gumroad](https://mshapalov.gumroad.com/l/grok-imagine-export-pro). To turn it on, paste the license key from
your receipt into the extension under Plan. One key works in 5 browsers.

## Questions

### I have thousands of creations. Will it get all of them?

Yes. It reads your whole library straight from Grok, including the old items the gallery never scrolls back to.

### Will it download everything again next time?

No. It remembers what's already in your folder, so you get no duplicates and no gaps.

### It says Grok wants to check that I'm not a robot. What now?

Open grok.com and wait until it shows your account. Leave that tab open and go back to the extension: the sync goes on by itself, through
that tab.

### Is anything uploaded?

No. Your images, videos and chats go straight from Grok to your computer. There's no server of ours in between and no
account to make. Details are in the [privacy policy](https://grokexport.myclaudeapp.com/privacy/).

### Why does it say I'm not signed in?

The extension reads your library through your grok.com sign-in. Open grok.com, sign in and sync again. If you use Grok inside
X, sign in on grok.com with X once.

### Can I open my chats in Obsidian or Notion?

Yes. In Obsidian, open the chats folder as a vault: each chat is a note with its title, dates and a link back to Grok. Notion
imports the same Markdown files.

### Is it made by xAI?

No. It's an independent tool, not affiliated with xAI or Grok. It only reads your own images, videos and chats.

## Report a problem

[Open an issue](https://github.com/mishafyi/grok-imagine-downloader/issues) and say what happened, in which browser, and which
version of the extension you have (your browser's extensions page shows it). Issues are public: leave out private pictures,
chats and your license key. To write privately, use the [support page](https://grokexport.myclaudeapp.com/support/).

More guides: [videos](https://grokexport.myclaudeapp.com/download-grok-imagine-videos/) ·
[chats](https://grokexport.myclaudeapp.com/export-grok-chats/) ·
[how the Grok downloaders compare](https://grokexport.myclaudeapp.com/compare/)
