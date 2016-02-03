<h1>
<a id="user-content-atc支持hlshds热备" class="anchor" href="#atc%E6%94%AF%E6%8C%81hlshds%E7%83%AD%E5%A4%87" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>ATC支持HLS/HDS热备</h1>

<p>RTMP的热备怎么做？当边缘回源时，上层出现故障，可以切换到另外一个上层，所以RTMP热备只需要指定多个上层/源站就可以。边缘在故障切换时，会重新连接新服务器，客户端连接还没有断开，所以看起来就像是编码器重新推流了，画面最多抖动一下或者卡一下。</p>

<p>HLS热备怎么做？边缘从某个源站拿不到ts切片时，会去另外一个服务器拿。所以就要求两个上层的ts切片一样，当然如果上层服务器都从一个源站取片，是没有问题的。</p>

<p>如果HLS的源站需要做热备，怎么办？参考：<a href="http://www.adobe.com/cn/devnet/adobe-media-server/articles/varnish-sample-for-failover.html">Adobe: HDS/HLS热备</a>，如下图所示：</p>

<div class="highlight highlight-source-shell"><pre>                        +----------+        +----------+
               +--ATC-<span class="pl-k">&gt;</span>-+  server  +--ATC-<span class="pl-k">&gt;</span>-+ packager +-+   +---------+
+----------+   <span class="pl-k">|</span> RTMP   +----------+ RTMP   +----------+ <span class="pl-k">|</span>   <span class="pl-k">|</span> Reverse <span class="pl-k">|</span>    +-------+
<span class="pl-k">|</span> encoder  +-<span class="pl-k">&gt;</span>-+                                         +-<span class="pl-k">&gt;</span>-+  Proxy  +--<span class="pl-k">&gt;</span>-+  CDN  +
+----------+   <span class="pl-k">|</span>        +----------+        +----------+ <span class="pl-k">|</span>   <span class="pl-k">|</span> (nginx) <span class="pl-k">|</span>    +-------+
               +--ATC-<span class="pl-k">&gt;</span>-+  server  +--ATC-<span class="pl-k">&gt;</span>-+ packager +-+   +---------+
                 RTMP   +----------+ RTMP   +----------+</pre></div>

<p>实际上，adobe文中所说的是encoder输出的是ATC RTMP流，也没有packager直接server就打包了。如果你需要自己做打包，譬如基于ffmpeg写个工具，自定义HLS流的打包，编码器可以将ATC RTMP流推送到SRS，SRS会以ATC RTMP形式不修改时间戳分发给你的工具。</p>

<p>所以ATC RTMP说白了就是绝对时间，server需要能接入绝对时间，若切片在server上则根据绝对时间切片，若server和ReverseProxy之间还有切片工具，那server应该给切片工具绝对时间。</p>

<h2>
<a id="user-content-srs配置atc" class="anchor" href="#srs%E9%85%8D%E7%BD%AEatc" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS配置ATC</h2>

<p>SRS默认ATC是关闭，即给客户端的RTMP流永远从0开始。若工具需要SRS不修改时间戳（只将sequence header和metadata调整为第一个音视频包的时间戳），可以打开ATC配置：</p>

<div class="highlight highlight-source-shell"><pre>vhost __defaultVhost__ {
    <span class="pl-c"># vhost for atc for hls/hds/rtmp backup.</span>
    <span class="pl-c"># generally, atc default to off, server delivery rtmp stream to client(flash) timestamp from 0.</span>
    <span class="pl-c"># when atc is on, server delivery rtmp stream by absolute time.</span>
    <span class="pl-c"># atc is used, for instance, encoder will copy stream to master and slave server,</span>
    <span class="pl-c"># server use atc to delivery stream to edge/client, where stream time from master/slave server</span>
    <span class="pl-c"># is always the same, client/tools can slice RTMP stream to HLS according to the same time,</span>
    <span class="pl-c"># if the time not the same, the HLS stream cannot slice to support system backup.</span>
    <span class="pl-c"># </span>
    <span class="pl-c"># @see http://www.adobe.com/cn/devnet/adobe-media-server/articles/varnish-sample-for-failover.html</span>
    <span class="pl-c"># @see http://www.baidu.com/#wd=hds%20hls%20atc</span>
    <span class="pl-c">#</span>
    <span class="pl-c"># default: off</span>
    atc             on<span class="pl-k">;</span>
}</pre></div>

<h2>
<a id="user-content-atc和flash的兼容性" class="anchor" href="#atc%E5%92%8Cflash%E7%9A%84%E5%85%BC%E5%AE%B9%E6%80%A7" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>ATC和flash的兼容性</h2>

<p>开启ATC之后，flash客户端播放SRS流时，流的起始时间不是0而是ATC时间。需要调整时间的包：</p>

<ul>
<li>sequence header: 调整为第一个音视频包的时间。若有gop cache，则调整为gop cache中的第一个音视频包的时间。</li>
<li>metadata: 调整为第一个音视频包的时间。nginx-rtmp没有调整metadata包的时间（为0），所以平均每20次就有一次卡死。</li>
</ul>

<p>经过测试，SRS打开和关闭ATC，flash播放器都能播放SRS的RTMP流。</p>

<h2>
<a id="user-content-atc和编码器" class="anchor" href="#atc%E5%92%8C%E7%BC%96%E7%A0%81%E5%99%A8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>ATC和编码器</h2>

<p>编码器开启atc之后，若在metadata中自动写入"bravo_atc"="true"，srs会自动的开启atc。</p>

<p>可以禁用这个功能：</p>

<div class="highlight highlight-source-shell"><pre>vhost atc.srs.com {
    <span class="pl-c"># whether enable the auto atc,</span>
    <span class="pl-c"># if enabled, detect the bravo_atc="true" in onMetaData packet,</span>
    <span class="pl-c"># set atc to on if matched.</span>
    <span class="pl-c"># always ignore the onMetaData if atc_auto is off.</span>
    <span class="pl-c"># default: on</span>
    atc_auto        off<span class="pl-k">;</span>
}</pre></div>

<p>将自动atc关闭即可。</p>