<h1><a id="user-content-live-streaming-transcode" class="anchor" href="#live-streaming-transcode" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Live Streaming Transcode</h1>

<p>SRS可以对推送到SRS的RTMP流进行转码，然后输出到RTMP服务器（也可以是SRS自己）。</p>

<h2>
<a id="user-content-use-scenario" class="anchor" href="#use-scenario" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Use Scenario</h2>

<p>FFMPEG的重要应用场景包括：</p>

<ul>
<li>推送一路高码率，转多路输出。譬如：游戏直播中，推送一路1080p流到SRS，SRS可以转码输出1080p/720p/576p多路，低码率可以给移动设备观看。这样节省了推流带宽（一般源站为BGP带宽，很贵），也减轻了客户端压力（譬如客户端边玩游戏边直播）。</li>
<li>支持多屏输出。譬如：网页推流（主播）编码为vp6/mp3或speex，推流到SRS后无法支持HLS（要求h264+aac），可以转码成h264+aac后切片成HLS或者推送到其他服务器再分发。</li>
<li>加水印。适用于需要对流进行加水印的情况，譬如打上自己的logo。SRS支持文字水印和图片水印，也可以支持视频作为水印，或者将两路流叠加（参考ffmpeg的用法）。</li>
<li>其他滤镜：SRS支持所有ffmpeg的滤镜。</li>
</ul>

<h2>
<a id="user-content-workflow" class="anchor" href="#workflow" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Workflow</h2>

<p>SRS转码的主要流程包括：</p>

<ol>
<li>编码器推送RTMP流到SRS的vhost。</li>
<li>SRS的vhost若配置了转码，则进行转码。</li>
<li>转码后，按照配置，推送到SRS本身或者其他RTMP服务器。</li>
</ol>

<h2>
<a id="user-content-transcode-config" class="anchor" href="#transcode-config" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Transcode Config</h2>

<p>SRS可以对vhost的所有的流转码，或者对某些app的流转码，或者对某些流转码。</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
vhost __defaultVhost__ {
    <span class="pl-c"># the streaming transcode configs.</span>
    transcode {
        <span class="pl-c"># whether the transcode enabled.</span>
        <span class="pl-c"># if off, donot transcode.</span>
        <span class="pl-c"># default: off.</span>
        enabled     on<span class="pl-k">;</span>
        <span class="pl-c"># the ffmpeg </span>
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg<span class="pl-k">;</span>
        <span class="pl-c"># the transcode engine for matched stream.</span>
        <span class="pl-c"># all matched stream will transcoded to the following stream.</span>
        <span class="pl-c"># the transcode set name(ie. hd) is optional and not used.</span>
        engine example {
            <span class="pl-c"># whether the engine is enabled</span>
            <span class="pl-c"># default: off.</span>
            enabled         on<span class="pl-k">;</span>
            <span class="pl-c"># input format, can be:</span>
            <span class="pl-c"># off, do not specifies the format, ffmpeg will guess it.</span>
            <span class="pl-c"># flv, for flv or RTMP stream.</span>
            <span class="pl-c"># other format, for example, mp4/aac whatever.</span>
            <span class="pl-c"># default: flv</span>
            iformat         flv<span class="pl-k">;</span>
            <span class="pl-c"># ffmpeg filters, follows the main input.</span>
            vfilter {
                <span class="pl-c"># the logo input file.</span>
                i               ./doc/ffmpeg-logo.png<span class="pl-k">;</span>
                <span class="pl-c"># the ffmpeg complex filter.</span>
                <span class="pl-c"># for filters, @see: http://ffmpeg.org/ffmpeg-filters.html</span>
                filter_complex  <span class="pl-s"><span class="pl-pds">'</span>overlay=10:10<span class="pl-pds">'</span></span><span class="pl-k">;</span>
            }
            <span class="pl-c"># video encoder name. can be:</span>
            <span class="pl-c">#       libx264: use h.264(libx264) video encoder.</span>
            <span class="pl-c">#       copy: donot encoder the video stream, copy it.</span>
            <span class="pl-c">#       vn: disable video output.</span>
            vcodec          libx264<span class="pl-k">;</span>
            <span class="pl-c"># video bitrate, in kbps</span>
            <span class="pl-c"># @remark 0 to use source video bitrate.</span>
            <span class="pl-c"># default: 0</span>
            vbitrate        1500<span class="pl-k">;</span>
            <span class="pl-c"># video framerate.</span>
            <span class="pl-c"># @remark 0 to use source video fps.</span>
            <span class="pl-c"># default: 0</span>
            vfps            25<span class="pl-k">;</span>
            <span class="pl-c"># video width, must be even numbers.</span>
            <span class="pl-c"># @remark 0 to use source video width.</span>
            <span class="pl-c"># default: 0</span>
            vwidth          768<span class="pl-k">;</span>
            <span class="pl-c"># video height, must be even numbers.</span>
            <span class="pl-c"># @remark 0 to use source video height.</span>
            <span class="pl-c"># default: 0</span>
            vheight         320<span class="pl-k">;</span>
            <span class="pl-c"># the max threads for ffmpeg to used.</span>
            <span class="pl-c"># default: 1</span>
            vthreads        12<span class="pl-k">;</span>
            <span class="pl-c"># x264 profile, @see x264 -help, can be:</span>
            <span class="pl-c"># high,main,baseline</span>
            vprofile        main<span class="pl-k">;</span>
            <span class="pl-c"># x264 preset, @see x264 -help, can be: </span>
            <span class="pl-c">#       ultrafast,superfast,veryfast,faster,fast</span>
            <span class="pl-c">#       medium,slow,slower,veryslow,placebo</span>
            vpreset         medium<span class="pl-k">;</span>
            <span class="pl-c"># other x264 or ffmpeg video params</span>
            vparams {
                <span class="pl-c"># ffmpeg options, @see: http://ffmpeg.org/ffmpeg.html</span>
                t               100<span class="pl-k">;</span>
                <span class="pl-c"># 264 params, @see: http://ffmpeg.org/ffmpeg-codecs.html#libx264</span>
                coder           1<span class="pl-k">;</span>
                b_strategy      2<span class="pl-k">;</span>
                bf              3<span class="pl-k">;</span>
                refs            10<span class="pl-k">;</span>
            }
            <span class="pl-c"># audio encoder name. can be:</span>
            <span class="pl-c">#       libfdk_aac: use aac(libfdk_aac) audio encoder.</span>
            <span class="pl-c">#       copy: donot encoder the audio stream, copy it.</span>
            <span class="pl-c">#       an: disable audio output.</span>
            acodec          libfdk_aac<span class="pl-k">;</span>
            <span class="pl-c"># audio bitrate, in kbps. [16, 72] for libfdk_aac.</span>
            <span class="pl-c"># @remark 0 to use source audio bitrate.</span>
            <span class="pl-c"># default: 0</span>
            abitrate        70<span class="pl-k">;</span>
            <span class="pl-c"># audio sample rate. for flv/rtmp, it must be:</span>
            <span class="pl-c">#       44100,22050,11025,5512</span>
            <span class="pl-c"># @remark 0 to use source audio sample rate.</span>
            <span class="pl-c"># default: 0</span>
            asample_rate    44100<span class="pl-k">;</span>
            <span class="pl-c"># audio channel, 1 for mono, 2 for stereo.</span>
            <span class="pl-c"># @remark 0 to use source audio channels.</span>
            <span class="pl-c"># default: 0</span>
            achannels       2<span class="pl-k">;</span>
            <span class="pl-c"># other ffmpeg audio params</span>
            aparams {
                <span class="pl-c"># audio params, @see: http://ffmpeg.org/ffmpeg-codecs.html#Audio-Encoders</span>
                <span class="pl-c"># @remark SRS supported aac profile for HLS is: aac_low, aac_he, aac_he_v2</span>
                profile:a   aac_low<span class="pl-k">;</span>
                bsf:a       aac_adtstoasc<span class="pl-k">;</span>
            }
            <span class="pl-c"># output format, can be:</span>
            <span class="pl-c">#       off, do not specifies the format, ffmpeg will guess it.</span>
            <span class="pl-c">#       flv, for flv or RTMP stream.</span>
            <span class="pl-c">#       other format, for example, mp4/aac whatever.</span>
            <span class="pl-c"># default: flv</span>
            oformat         flv<span class="pl-k">;</span>
            <span class="pl-c"># output stream. variables:</span>
            <span class="pl-c">#       [vhost] the input stream vhost.</span>
            <span class="pl-c">#       [port] the intput stream port.</span>
            <span class="pl-c">#       [app] the input stream app.</span>
            <span class="pl-c">#       [stream] the input stream name.</span>
            <span class="pl-c">#       [engine] the tanscode engine name.</span>
            output          rtmp://127.0.0.1:[port]/[app]<span class="pl-k">?</span>vhost=[vhost]/[stream]_[engine]<span class="pl-k">;</span>
        }
    }
}</pre></div>

<p>该配置对频道的所有流转码。譬如：</p>

<ul>
<li>推送流：rtmp://dev:1935/live/livestream</li>
<li>观看原始流：rtmp://dev:1935/live/livestream</li>
<li>观看转码流：rtmp://dev:1935/live/livestream_ff</li>
</ul>

<p>输出配置使用了变量替换，主要的参数是：</p>

<ul>
<li>[vhost] 输入流的vhost。譬如：dev</li>
<li>[port] 输入流的端口。譬如：1935</li>
<li>[app] 输入流的app。譬如：live</li>
<li>[stream] 输入流名称。譬如：livestream</li>
<li>[engine] 转码engine名称，engine后面就是名称。譬如：ff
注意：转码会使用自动检测，保证推送到自己的流不会被再次转码。但转码推送到SRS自己的流可以被切片成HLS。譬如，若开启了HLS，上面的live/livestream，和转码出来的流live/livestream_ff都能观看HLS。</li>
</ul>

<p>对app或流转码时，只要在transcode后面加app和stream就可以。譬如：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
vhost __defaultVhost__ {
    <span class="pl-c"># 对app为live的所有流转码</span>
    transcode live{
    }
}</pre></div>

<p>以及对指定的流转码：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
vhost __defaultVhost__ {
    <span class="pl-c"># 对app为live并且流名称为livestream的流转码</span>
    transcode live/livestream{
    }
}</pre></div>

<h2>
<a id="user-content-transcode-rulers" class="anchor" href="#transcode-rulers" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Transcode Rulers</h2>

<p>SRS的转码参数全是FFMPEG的参数，有些参数SRS做了自定义，见下表。</p>

<table>
<thead>
<tr>
<th>SRS参数</th>
<th>FFMPEG参数</th>
<th>实例</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td>vcodec</td>
<td>vcodec</td>
<td>ffmpeg ... -vcodec libx264 ...</td>
<td>指定视频编码器</td>
</tr>
<tr>
<td>vbitrate</td>
<td>b:v</td>
<td>ffmpeg ... -b:v 500000 ...</td>
<td>输出的视频码率</td>
</tr>
<tr>
<td>vfps</td>
<td>r</td>
<td>ffmpeg ... -r 25 ...</td>
<td>输出的视频帧率</td>
</tr>
<tr>
<td>vwidth/vheight</td>
<td>s</td>
<td>ffmpeg ... -s 400x300 -aspect 400:300 ...</td>
<td>输出的视频宽度x高度，以及宽高比</td>
</tr>
<tr>
<td>vthreads</td>
<td>threads</td>
<td>ffmpeg ... -threads 8 ...</td>
<td>编码线程数</td>
</tr>
<tr>
<td>vprofile</td>
<td>profile:v</td>
<td>ffmpeg ... -profile:v high ...</td>
<td>编码x264的profile</td>
</tr>
<tr>
<td>vpreset</td>
<td>preset</td>
<td>ffmpeg ... -preset medium ...</td>
<td>编码x264的preset</td>
</tr>
<tr>
<td>acodec</td>
<td>acodec</td>
<td>ffmpeg ... -acodec libfdk_aac ...</td>
<td>音频编码器</td>
</tr>
<tr>
<td>abitrate</td>
<td>b:a</td>
<td>ffmpeg ... -b:a 70000 ...</td>
<td>音频输出码率。libaacplus：16-72k。libfdk_aac没有限制。</td>
</tr>
<tr>
<td>asample_rate</td>
<td>ar</td>
<td>ffmpeg ... -ar 44100 ...</td>
<td>音频采样率</td>
</tr>
<tr>
<td>achannels</td>
<td>ac</td>
<td>ffmpeg ... -ac 2 ...</td>
<td>音频声道</td>
</tr>
</tbody>
</table>

<p>另外，还有三个是可以加其他ffmpeg参数：</p>

<ul>
<li>vfilter：添加在vcodec之前的滤镜参数。</li>
<li>vparams：添加在vcodec之后，acodec之前的视频编码参数。</li>
<li>aparams：添加在acodec之后，-y之前的音频编码参数。</li>
</ul>

<p>这些参数应用的顺序是：</p>

<div class="highlight highlight-source-shell"><pre>ffmpeg -f flv -i <span class="pl-k">&lt;</span>input_rtmp<span class="pl-k">&gt;</span> {vfilter} -vcodec ... {vparams} -acodec ... {aparams} -f flv -y {output}</pre></div>

<p>具体参数可以查看SRS的日志，譬如：</p>

<div class="highlight highlight-source-shell"><pre>[2014-02-28 21:38:09.603][4][trace][start] start transcoder, 
log: ./objs/logs/encoder-__defaultVhost__-live-livestream.log, 
params: ./objs/ffmpeg/bin/ffmpeg -f flv -i 
rtmp://127.0.0.1:1935/live<span class="pl-k">?</span>vhost=__defaultVhost__/livestream 
-vcodec libx264 -b:v 500000 -r 25.00 -s 768x320 -aspect 768:320 
-threads 12 -profile:v main -preset medium -acodec libfdk_aac 
-b:a 70000 -ar 44100 -ac 2 -f flv 
-y rtmp://127.0.0.1:1935/live<span class="pl-k">?</span>vhost=__defaultVhost__/livestream_ff </pre></div>

<h2>
<a id="user-content-ffmpeg-log-path" class="anchor" href="#ffmpeg-log-path" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>FFMPEG Log Path</h2>

<p>FFMPEG启动后，SRS会将stdout和stderr都定向到日志文件，譬如<code>./objs/logs/encoder-__defaultVhost__-live-livestream.log</code>，有时候日志会比较大。可以配置ffmpeg输出较少日志：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
vhost __defaultVhost__ {
    transcode {
        enabled     on<span class="pl-k">;</span>
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg<span class="pl-k">;</span>
        engine ff {
            enabled         on<span class="pl-k">;</span>
            vfilter {
                <span class="pl-c"># -v quiet</span>
                v           quiet<span class="pl-k">;</span>
            }
            vcodec          libx264<span class="pl-k">;</span>
            vbitrate        500<span class="pl-k">;</span>
            vfps            25<span class="pl-k">;</span>
            vwidth          768<span class="pl-k">;</span>
            vheight         320<span class="pl-k">;</span>
            vthreads        12<span class="pl-k">;</span>
            vprofile        main<span class="pl-k">;</span>
            vpreset         medium<span class="pl-k">;</span>
            vparams {
            }
            acodec          libfdk_aac<span class="pl-k">;</span>
            abitrate        70<span class="pl-k">;</span>
            asample_rate    44100<span class="pl-k">;</span>
            achannels       2<span class="pl-k">;</span>
            aparams {
            }
            output          rtmp://127.0.0.1:[port]/[app]<span class="pl-k">?</span>vhost=[vhost]/[stream]_[engine]<span class="pl-k">;</span>
        }
    }
}</pre></div>

<p>对ffmpeg添加<code>-v quiet</code>参数即可。</p>

<h2>
<a id="user-content-copy-without-transcode" class="anchor" href="#copy-without-transcode" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Copy Without Transcode</h2>

<p>可以配置vcodec/acodec copy，实现不转码。譬如，视频为h264编码，但是音频是mp3/speex，需要转码音频为aac，然后切片为HLS输出。</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
vhost __defaultVhost__ {
    transcode {
        enabled     on<span class="pl-k">;</span>
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg<span class="pl-k">;</span>
        engine ff {
            enabled         on<span class="pl-k">;</span>
            vcodec          copy<span class="pl-k">;</span>
            acodec          libfdk_aac<span class="pl-k">;</span>
            abitrate        70<span class="pl-k">;</span>
            asample_rate    44100<span class="pl-k">;</span>
            achannels       2<span class="pl-k">;</span>
            aparams {
            }
            output          rtmp://127.0.0.1:[port]/[app]<span class="pl-k">?</span>vhost=[vhost]/[stream]_[engine]<span class="pl-k">;</span>
        }
    }
}</pre></div>

<p>或者拷贝视频和音频：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
vhost __defaultVhost__ {
    transcode {
        enabled     on<span class="pl-k">;</span>
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg<span class="pl-k">;</span>
        engine ff {
            enabled         on<span class="pl-k">;</span>
            vcodec          copy<span class="pl-k">;</span>
            acodec          copy<span class="pl-k">;</span>
            output          rtmp://127.0.0.1:[port]/[app]<span class="pl-k">?</span>vhost=[vhost]/[stream]_[engine]<span class="pl-k">;</span>
        }
    }
}</pre></div>

<h2>
<a id="user-content-drop-video-or-audio" class="anchor" href="#drop-video-or-audio" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Drop Video or Audio</h2>

<p>可以禁用视频或者音频，只输出音频或视频。譬如，电台可以丢弃视频，对音频转码为aac后输出HLS。</p>

<p>可以配置vcodec为vn，acodec为an实现禁用。例如：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
vhost __defaultVhost__ {
    transcode {
        enabled     on<span class="pl-k">;</span>
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg<span class="pl-k">;</span>
        engine vn {
            enabled         on<span class="pl-k">;</span>
            vcodec          vn<span class="pl-k">;</span>
            acodec          libfdk_aac<span class="pl-k">;</span>
            abitrate        45<span class="pl-k">;</span>
            asample_rate    44100<span class="pl-k">;</span>
            achannels       2<span class="pl-k">;</span>
            aparams {
            }
            output          rtmp://127.0.0.1:[port]/[app]<span class="pl-k">?</span>vhost=[vhost]/[stream]_[engine]<span class="pl-k">;</span>
        }
    }
}</pre></div>

<p>该配置只输出纯音频，编码为aac。</p>

<h2>
<a id="user-content-other-transcode-config" class="anchor" href="#other-transcode-config" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Other Transcode Config</h2>

<p>conf/full.conf中有很多FFMPEG转码配置的实例，也可以参考ffmpeg的命令行。</p>

<ul>
<li>mirror.transcode.srs.com 将视频流上半截，翻转到下半截，看起来像个镜子。</li>
<li>drawtext.transcode.srs.com 加文字水印。</li>
<li>crop.transcode.srs.com 剪裁视频。</li>
<li>logo.transcode.srs.com 添加图片logo。</li>
<li>audio.transcode.srs.com 只对音频转码。</li>
<li>copy.transcode.srs.com 不转码只转封装，类似于SRS的Forward。</li>
<li>all.transcode.srs.com 转码参数的详细说明。</li>
<li>ffempty.transcode.srs.com 一个ffmpeg的mock，不转码只打印参数。</li>
<li>app.transcode.srs.com 对指定的app的流转码。</li>
<li>stream.transcode.srs.com 对指定的流转码。</li>
<li>vn.transcode.srs.com 只输出音频，禁止视频输出。</li>
</ul>

<h2>
<a id="user-content-transcode-on-arm-cpu" class="anchor" href="#transcode-on-arm-cpu" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Transcode on ARM cpu</h2>

<p>SRS可以在ARM下调用系统的ffmpeg转码，参考：<a href="v1_CN_ARMTranscode">Raspberry pi 转码</a></p>

<p>注意：使用自己的工具时，需要禁用ffmpeg，但是打开transcode选项：<code>--with-transcode --without-ffmpeg</code>，这样就不会编译ffmpeg，但是编译了直播转码功能。参考：<a href="v2_CN_Build">Build</a></p>

<h2>
<a id="user-content-ffmpeg-transcode-the-stream-by-flash-encoder" class="anchor" href="#ffmpeg-transcode-the-stream-by-flash-encoder" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>FFMPEG Transcode the Stream by Flash encoder</h2>

<p>flash可以当作编码器推流，参考演示中的编码器或者视频会议。flash只支持speex/nellymoser/pcma/pcmu，但flash会有一个特性，没有声音时就没有音频包。FFMPEG会依赖于这些音频包，如果没有会认为没有音频。</p>

<p>所以FFMPEG用来转码flash推上来的RTMP流时，可能会有一个问题：ffmpeg认为没有音频。</p>

<p>另外，FFMPEG取flash的流的时间会很长，也可能是在等待这些音频包。</p>

<h2>
<a id="user-content-ffmpeg" class="anchor" href="#ffmpeg" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>FFMPEG</h2>

<p>FFMPEG相关链接：</p>

<ul>
<li><a href="http://ffmpeg.org">ffmpeg.org</a></li>
<li><a href="http://ffmpeg.org/ffmpeg.html">ffmpeg命令行</a></li>
<li><a href="http://ffmpeg.org/ffmpeg-filters.html">ffmpeg滤镜</a></li>
<li><a href="http://ffmpeg.org/ffmpeg-codecs.html">ffmpeg编解码参数</a></li>
</ul>