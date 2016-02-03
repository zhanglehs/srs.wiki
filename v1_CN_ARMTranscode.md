<h1><a id="user-content-arm转码" class="anchor" href="#arm%E8%BD%AC%E7%A0%81" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>ARM转码</h1>

<p>ARM下，譬如raspberry pi，转码音频还是可行的。ffmpeg转码音频的CPU占用50%。</p>

<h2>
<a id="user-content-编译" class="anchor" href="#%E7%BC%96%E8%AF%91" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>编译</h2>

<p>使用系统的ffmpeg转码时，需要禁止srs编译ffmpeg，同时打开transcode选项：<code>--with-transcode --without-ffmpeg</code>，这样就不会编译ffmpeg，但是编译了直播转码功能。参考：<a href="v1_CN_Build">Build</a></p>

<h2>
<a id="user-content-配置文件" class="anchor" href="#%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>配置文件</h2>

<p>使用下面的配置：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
http_stream {
    enabled         on<span class="pl-k">;</span>
    listen          8080<span class="pl-k">;</span>
    dir             ./objs/nginx/html<span class="pl-k">;</span>
}
vhost __defaultVhost__ {
    transcode {
        enabled     on<span class="pl-k">;</span>
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg<span class="pl-k">;</span>
        engine arm_aonly {
            enabled         on<span class="pl-k">;</span>
            vcodec          copy<span class="pl-k">;</span>
            acodec          aac<span class="pl-k">;</span>
            abitrate        48<span class="pl-k">;</span>
            asample_rate    44100<span class="pl-k">;</span>
            achannels       2<span class="pl-k">;</span>
            aparams {
                strict experimental<span class="pl-k">;</span>
            }
            output          rtmp://127.0.0.1:[port]/[app]<span class="pl-k">?</span>vhost=hls/[stream]<span class="pl-k">;</span>
        }
    }
}

vhost hls {
    hls {
        enabled         on<span class="pl-k">;</span>
        hls_path        ./objs/nginx/html<span class="pl-k">;</span>
        hls_fragment    10<span class="pl-k">;</span>
        hls_window      60<span class="pl-k">;</span>
    }
}</pre></div>

<h2>
<a id="user-content-运行" class="anchor" href="#%E8%BF%90%E8%A1%8C" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>运行</h2>

<p>启动后CPU占用：</p>

<div class="highlight highlight-source-shell"><pre>top - 07:07:07 up 38 min,  2 users,  load average: 0.96, 0.58, 0.44
Tasks:  74 total,   3 running,  71 sleeping,   0 stopped,   0 zombie
%Cpu(s): 53.2 us, 14.9 sy,  0.0 ni, 28.2 id,  0.0 wa,  0.0 hi,  3.6 si,  0.0 st
KiB Mem:    383156 total,   168808 used,   214348 free,    11704 buffers
KiB Swap:   102396 total,        0 used,   102396 free,   117676 cached

  PID USER      PR  NI  VIRT  RES  SHR S  %CPU %MEM    TIME+  COMMAND
 3592 winlin    20   0 41620  13m 3880 R  52.1  3.5   1:32.72 ./objs/ffmpeg/bin/ffmpeg 
-f flv -i rtmp://127.0.0.1:1935/l 
 3591 winlin    20   0  3400 1464 1056 R  17.4  0.4   0:29.06 ./objs/srs -c console.conf</pre></div>

<p>启动的转码进程：</p>

<div class="highlight highlight-source-shell"><pre>winlin@raspberrypi:<span class="pl-k">~</span>/srs$ ps aux<span class="pl-k">|</span>grep ffmpeg
winlin    3592 51.2  3.4  41620 13408 pts/0    R+   07:04   1:43 ./objs/ffmpeg/bin/ffmpeg 
-f flv -i rtmp://127.0.0.1:1935/live<span class="pl-k">?</span>vhost=__defaultVhost__/livestream -vcodec copy 
-acodec aac -b:a 48000 -ar 44100 -ac 2 -strict experimental -f flv 
-y rtmp://127.0.0.1:1935/live<span class="pl-k">?</span>vhost=hls/livestream</pre></div>

<p>生成的文件：</p>

<div class="highlight highlight-source-shell"><pre>winlin@raspberrypi:<span class="pl-k">~</span>/srs$ ll objs/nginx/html/live/
total 6.1M
-rw-r--r-- 1 winlin winlin 936K Apr  5 07:07 livestream-21.ts
-rw-r--r-- 1 winlin winlin 935K Apr  5 07:08 livestream-22.ts
-rw-r--r-- 1 winlin winlin 155K Apr  5 07:08 livestream-23.ts
-rw-r--r-- 1 winlin winlin 833K Apr  5 07:08 livestream-24.ts
-rw-r--r-- 1 winlin winlin 905K Apr  5 07:08 livestream-25.ts
-rw-r--r-- 1 winlin winlin 934K Apr  5 07:08 livestream-26.ts
-rw-r--r-- 1 winlin winlin 933K Apr  5 07:08 livestream-27.ts
-rw-r--r-- 1 winlin winlin 529K Apr  5 07:09 livestream-28.ts.tmp
-rw-r--r-- 1 winlin winlin  155 Apr  5 06:43 livestream.html
-rw-r--r-- 1 winlin winlin  339 Apr  5 07:08 livestream.m3u8</pre></div>