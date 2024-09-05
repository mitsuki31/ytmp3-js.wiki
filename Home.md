# Welcome to YTMP3-JS's Wiki! 🔭 

## About

**YTMP3-JS** is a Node.js module that provides a simple API to download and convert YouTube videos into MP3 format. It is designed for Linux environments, with special support for Termux on Android, but also works on Windows.

## Features
- **YouTube to MP3 Conversion**: Easily convert YouTube videos to MP3 format.
- **Cross-platform**: Works on Linux, Windows, macOS, and also Termux (Android).
- **Efficient and Fast**: Optimized for asynchronous operations.
- **Customizable**: Supports various configuration options to fine-tune the conversion process.
- **FFmpeg Integration**: Uses [FFmpeg][ffmpeg] for high-quality audio processing.

## Installation

```bash
npm install -g ytmp3-js
```

## Getting Started

YTMP3-JS offers flexible ways to download YouTube videos into audio files and typically will saved them as [AAC (Advanced Audio Coding)](https://en.wikipedia.org/wiki/Advanced_Audio_Coding) unless being converted to specified format. Below are examples showing how to use the command-line interface (CLI) and JavaScript APIs for single and batch downloads.

### Using Command Line

With the command-line tool, you can download a single YouTube video directly by running:

```bash
ytmp3 https://www.youtube.com/watch?v=example -o /home/downloads
```

Or if you want to download multiple YouTube videos, you can supply more URLs to command line arguments.

```bash
ytmp3 <URL1> <URL2> <URL3> -o /home/downloads
```

These commands will download the YouTube video to AAC format, saving it in the specified output directory.

---

### Using JavaScript APIs (Programmatic)

You can also programmatically download and convert YouTube videos with YTMP3-JS in a Node.js environment.

#### Single Video Download

To download and convert a single YouTube video:

```javascript
const ytmp3 = require('ytmp3-js');
// For ESM: import ytmp3 from 'ytmp3-js';

ytmp3.singleDownload('https://www.youtube.com/watch?v=example', { outDir: '/home/downloads' })
  .then((outFile) => console.log('Download complete:', outFile))
  .catch((error) => console.error('An error occurred:', error));
```

This will download the video, convert it to MP3, and save it in the provided directory.

#### Batch Download

YTMP3-JS also supports batch downloads, allowing you to process multiple videos at once by reading a file that contains a list of YouTube URLs (one URL per line).

<details>
<summary>Example of <code>downloads.txt</code></summary>

```txt
https://www.youtube.com/watch?v=VIDEO_ID1
https://music.youtube.com/watch?v=VIDEO_ID2
https://youtu.be/VIDEO_ID3
```

</details>

To download and convert multiple videos:

```javascript
const ytmp3 = require('ytmp3-js');
// For ESM: import ytmp3 from 'ytmp3-js';

const batchFile = 'path/to/downloads.txt';
ytmp3.batchDownload(batchFile, { outDir: '/home/downloads' })
  .then((outFiles) => console.log('Downloads complete:', outFiles))  // Returns a list of output files
  .catch((error) => console.error('An error occurred:', error));
```

This command processes each URL in the file, downloads, and converts them to MP3 format, saving them in the specified output directory.

> [!NOTE]  
> This function does not download all of them with parallel method that can cause race conditions and connection issue for low bandwidth connection, instead the function will retrieve the video information and then download them sequentially.

## Contributing

We welcome contributions! If you're interested in contributing, please read our [Code of Conduct](https://github.com/mitsuki31/ytmp3-js/blob/master/CODE_OF_CONDUCT.md).

## License

YTMP3-JS is licensed under the MIT License. See the full license [here](https://github.com/mitsuki31/ytmp3-js/blob/master/LICENSE).


<!-- LINKS -->
[ffmpeg]: https://ffmpeg.org