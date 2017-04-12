Welcome to the eDap wiki!

The following diff is the difference between:
- playing aiffs with aurora (16bit at least)
- not playing aiffs but playing wavs





    diff --git a/third-party/jplayer/js/jquery.jplayer.js b/third-party/jplayer/js/jquery.jplayer.js
    index 039b063de9c95d6a0a4503893ae9bef13c994e06..a8963d294cc22c928748d5b041417659724d8afd 100644
    --- a/third-party/jplayer/js/jquery.jplayer.js
    +++ b/third-party/jplayer/js/jquery.jplayer.js
    @@ -491,9 +491,10 @@
            },
            options: { // Instanced in $.jPlayer() constructor
                swfPath: "js", // Path to jquery.jplayer.swf. Can be relative, absolute or server root relative.
    -			solution: "aurora", // Valid solutions: html, flash, aurora. Order defines priority. 1st is highest,
    -			supplied: "mp3", // Defines which formats jPlayer will try and support and the priority by the order. 1st is highest,
    -			auroraFormats: "mp3,wav,m4a,flac,oga,aiff", // List the aurora.js codecs being loaded externally. Its core supports "wav". Specify format in jPlayer context. EG., The aac.js codec gives the "m4a" format.
    +			solution: "html, aurora", // Valid solutions: html, flash, aurora. Order defines priority. 1st is highest,
    +			supplied: "mp3,wav,m4a,flac,oga,aiff", // Defines which formats jPlayer will try and support and the priority by the order. 1st is highest,
    +			//auroraFormats: "mp3,wav,m4a,flac,oga,aiff", // List the aurora.js codecs being loaded externally. Its core supports "wav". Specify format in jPlayer context. EG., The aac.js codec gives the "m4a" format.
    +			auroraFormats: "aiff", // List the aurora.js codecs being loaded externally. Its core supports "wav". Specify format in jPlayer context. EG., The aac.js codec gives the "m4a" format.
                preload: 'metadata',  // HTML5 Spec values: none, metadata, auto.
                volume: 0.8, // The volume. Number 0 to 1.
                muted: false,