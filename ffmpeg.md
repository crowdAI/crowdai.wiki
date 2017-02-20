### Background

ffmpeg is used to convert animated gifs to mp4 format.

### Installation

The **.buildpack** file in the project root references the buildpack. This buildpack tracks the compiled code from the ffmpeg website.


### Install on Heroku Instance

```bash
heroku create --buildpack https://github.com/jonathanong/heroku-buildpack-ffmpeg-latest.git
```

