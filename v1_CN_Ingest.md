<h1><a id="user-content-采集" class="anchor" href="#%E9%87%87%E9%9B%86" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>采集</h1>

<p>采集(Ingest)指的是将文件（flv，mp4，mkv，avi，rmvb等等），流（RTMP，RTMPT，RTMPS，RTSP，HTTP，HLS等等），设备等的数据，转封装为RTMP流（若编码不是h264/aac则需要转码），推送到SRS。</p>

<p>采集基本上就是使用FFMPEG作为编码器，或者转封装器，将外部流主动抓取到SRS。</p>

<p>采集的部署实例参考：<a href="v1_CN_SampleIngest">Ingest</a></p>

<h2>
<a id="user-content-应用场景" class="anchor" href="#%E5%BA%94%E7%94%A8%E5%9C%BA%E6%99%AF" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>应用场景</h2>

<p>采集的主要应用场景包括：</p>

<ul>
<li>虚拟直播：将文件编码为直播流。可以指定多个文件后，SRS会循环播放。</li>
<li>RTSP摄像头对接：以前安防摄像头都支持访问RTSP地址，RTSP无法在互联网播放。可以将RTSP采集后，以RTMP推送到SRS，后面的东西就不用讲了。</li>
<li>直接采集设备：SRS采集功能可以作为编码器采集设备上的未压缩图像数据，譬如video4linux和alsa设备，编码为h264/aac后输出RTMP到SRS。</li>
<li>将HTTP流采集为RTMP：有些老的设备，能输出HTTP的ts或FLV流，可以采集后转封装为RTMP，支持HLS输出。</li>
</ul>

<p>总之，采集的应用场景主要是“SRS拉流”；能拉任意的流，只要ffmpeg支持；不是h264/aac都没有关系，ffmpeg能转码。</p>

<p>SRS默认是支持“推流”，即等待编码器推流上来，可以是专门的编码设备，FMLE，ffmpeg，xsplit，flash等等。</p>

<p>如此，SRS的接入方式可以是“推流到SRS”和“SRS主动拉流”，基本上作为源站的功能就完善了。</p>

<h2>
<a id="user-content-编译" class="anchor" href="#%E7%BC%96%E8%AF%91" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>编译</h2>

<p>Ingest需要在编译时打开：<code>--with-ingest</code>。参考：<a href="v1_CN_Build">Build</a></p>

<p>Ingest默认使用自带的ffmpeg，也可以不编译ffmpeg，使用自己的编转码工具。禁用默认的ffmpeg在编译时指定<code>--without-ffmpeg</code>即可。参考：<a href="v1_CN_Build">Build</a></p>

<h2>
<a id="user-content-配置" class="anchor" href="#%E9%85%8D%E7%BD%AE" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>配置</h2>

<p>Ingest的配置如下：</p>

<div class="highlight highlight-source-shell"><pre>vhost your_vhost {
    <span class="pl-c"># ingest file/stream/device then push to SRS over RTMP.</span>
    <span class="pl-c"># the name/id used to identify the ingest, must be unique in global.</span>
    <span class="pl-c"># ingest id is used in reload or http api management.</span>
    ingest livestream {
        <span class="pl-c"># whether enabled ingest features</span>
        <span class="pl-c"># default: off</span>
        enabled      on<span class="pl-k">;</span>
        <span class="pl-c"># input file/stream/device</span>
        <span class="pl-c"># @remark only support one input.</span>
        input {
            <span class="pl-c"># the type of input.</span>
            <span class="pl-c"># can be file/stream/device, that is,</span>
            <span class="pl-c">#   file: ingest file specifies by url.</span>
            <span class="pl-c">#   stream: ingest stream specifeis by url.</span>
            <span class="pl-c">#   device: not support yet.</span>
            <span class="pl-c"># default: file</span>
            <span class="pl-c1">type</span>    file<span class="pl-k">;</span>
            <span class="pl-c"># the url of file/stream.</span>
            url     ./doc/source.200kbps.768x320.flv<span class="pl-k">;</span>
        }
        <span class="pl-c"># the ffmpeg </span>
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg<span class="pl-k">;</span>
        <span class="pl-c"># the transcode engine, @see all.transcode.srs.com</span>
        <span class="pl-c"># @remark, the output is specified following.</span>
        engine {
            <span class="pl-c"># @see enabled of transcode engine.</span>
            <span class="pl-c"># if disabled or vcodec/acodec not specified, use copy.</span>
            <span class="pl-c"># default: off.</span>
            enabled          off<span class="pl-k">;</span>
            <span class="pl-c"># output stream. variables:</span>
            <span class="pl-c"># [vhost] current vhost which start the ingest.</span>
            <span class="pl-c"># [port] system RTMP stream port.</span>
            output          rtmp://127.0.0.1:[port]/live<span class="pl-k">?</span>vhost=[vhost]/livestream<span class="pl-k">;</span>
        }
    }
}</pre></div>

<p>ingest指令后面是ingest的id，全局需要唯一，用来标识这个ingest。在reload/http-api管理时才知道操作的是哪个。譬如，reload时用来检测哪些ingest更新了，需要通知那些已经存在的ingest，停止已经不存在的ingest。</p>

<p>其中，<code>type</code>指定了输入的几种类型：</p>

<ul>
<li>file: 输入为文件，url指定了文件的路径。srs会给ffmpeg传递-re参数。</li>
<li>stream: 输入为流，url指定了流地址。</li>
<li>device: 暂时不支持。</li>
</ul>

<p><code>engine</code>指定了转码引擎参数：</p>

<ul>
<li>enabled: 指定是否转码，若off或者vcodec/acodec没有指定，则不转码，使用ffmpeg-copy。</li>
<li>output：输出路径。有两个变量可以使用：port为系统侦听的RTMP端口，vhost为配置了ingest的vhost。</li>
<li>其他参考转码的配置：<a href="v1_CN_FFMPEG">FFMPEG</a>
</li>
</ul>

<p>注意：engine默认为copy，当：</p>

<ul>
<li>engine的enabled为off，没有开启转码engine，则使用copy。</li>
<li>engine的vcodec/acodec没有指定，则使用copy。</li>
</ul>

<h2>
<a id="user-content-采集多个文件" class="anchor" href="#%E9%87%87%E9%9B%86%E5%A4%9A%E4%B8%AA%E6%96%87%E4%BB%B6" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>采集多个文件。</h2>

<p>实现方法：</p>

<ul>
<li>可以把输入文件变成文件列表。自己写工具实现采集列表。</li>
</ul>

<p>参考：<a href="https://github.com/simple-rtmp-server/srs/issues/55">https://github.com/simple-rtmp-server/srs/issues/55</a></p>