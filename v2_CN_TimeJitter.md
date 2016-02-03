<h1>
<a id="user-content-timejitter" class="anchor" href="#timejitter" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>TimeJitter</h1>

<p>描述了SRS的时间戳矫正机制。</p>

<h2>
<a id="user-content-rtmp-monotonically-increase-timestamp" class="anchor" href="#rtmp-monotonically-increase-timestamp" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>RTMP Monotonically Increase Timestamp</h2>

<p>RTMP要求流的时间戳是单增的，视频流的时间戳单增，音频流的时间戳单增。所谓单增就是指单调递增，所谓单调递增就是包的时间戳越来越大。所谓越来越大就是......数字越来越大。</p>

<p>单增有两种情况：</p>

<ul>
<li>分别单增：指的是视频是单增的，音频是单增的，但是流（混合了音频和视频）是不单增的。</li>
<li>流单增：指的不仅仅是分别单增，而且流里面的包永远是单增的。</li>
</ul>

<p>RTMP协议没有说道要求什么级别的单增，但一般指流单增。</p>

<p>如果非单增会怎样？有些服务器会断开连接，librtmp会报错，flash客户端会播放不了之类。但是，实际上并没有那么恐怖（还是保持单增好点，毕竟RTMP协议里说到这个了），所以有些编码器出来的流不是单增也能播放，特别是用vlc播放之类。</p>

<h2>
<a id="user-content-timestamp-jitter" class="anchor" href="#timestamp-jitter" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Timestamp Jitter</h2>

<p>如果流不是单增的怎么办？SRS采用非常简单的算法保证它是单增的。如果不是单增就把时间戳增量设为40（即fps为25）。这个机制就是SRS的时间戳矫正机制。</p>

<p>有几处地方用到了时间戳矫正：</p>

<ul>
<li>RTMP流分发：可以设置vhost的time_jitter来选择矫正机制。分发给客户端的RTMP流的时间戳矫正机制。</li>
<li>DVR录制：可以设置vhost的dvr的time_jitter来配置矫正机制。录制为flv文件的时间戳处理机制。</li>
<li>HLS：打开时间戳矫正机制。</li>
<li>Forward：打开时间戳矫正机制。</li>
<li>HTTP Audio Stream Fast Cache: 和RTMP一样，即在vhost中配置，参考<code>fast_cache</code>.</li>
</ul>

<p>如果你的编码器只能做到分别单增（对音频和视频分别编码的情况很常见），那么可以关闭时间戳矫正。</p>

<h2>
<a id="user-content-config" class="anchor" href="#config" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Config</h2>

<p>在vhost中配置时间戳矫正：</p>

<div class="highlight highlight-source-shell"><pre>vhost jitter.srs.com {
    <span class="pl-c"># about the stream monotonically increasing:</span>
    <span class="pl-c">#   1. video timestamp is monotonically increasing, </span>
    <span class="pl-c">#   2. audio timestamp is monotonically increasing,</span>
    <span class="pl-c">#   3. video and audio timestamp is interleaved monotonically increasing.</span>
    <span class="pl-c"># it's specified by RTMP specification, @see 3. Byte Order, Alignment, and Time Format</span>
    <span class="pl-c"># however, some encoder cannot provides this feature, please set this to off to ignore time jitter.</span>
    <span class="pl-c"># the time jitter algorithm:</span>
    <span class="pl-c">#   1. full, to ensure stream start at zero, and ensure stream monotonically increasing.</span>
    <span class="pl-c">#   2. zero, only ensure sttream start at zero, ignore timestamp jitter.</span>
    <span class="pl-c">#   3. off, disable the time jitter algorithm, like atc.</span>
    <span class="pl-c"># default: full</span>
    time_jitter             full<span class="pl-k">;</span>
    <span class="pl-c"># whether use the mix algorithm to correct the timestamp.</span>
    <span class="pl-c"># if on, always ensure the timestamp of audio+video is monotonically increase.</span>
    <span class="pl-c"># if off, use time_jitter to correct the timestamp if required.</span>
    <span class="pl-c"># default: off</span>
    mix_correct             off<span class="pl-k">;</span>
}</pre></div>

<p>其中，vhost的<code>mix_correct</code>配置，能将分别单增的音频和视频流，变成混合单增的流。</p>

<p>在DVR中配置时间戳矫正：</p>

<pre><code>vhost dvr.srs.com {
    # dvr RTMP stream to file,
    # start to record to file when encoder publish,
    # reap flv according by specified dvr_plan.
    # http callbacks:
    # @see http callback on_dvr_hss_reap_flv on http_hooks section.
    dvr {
        # about the stream monotonically increasing:
        #   1. video timestamp is monotonically increasing, 
        #   2. audio timestamp is monotonically increasing,
        #   3. video and audio timestamp is interleaved monotonically increasing.
        # it's specified by RTMP specification, @see 3. Byte Order, Alignment, and Time Format
        # however, some encoder cannot provides this feature, please set this to off to ignore time jitter.
        # the time jitter algorithm:
        #   1. full, to ensure stream start at zero, and ensure stream monotonically increasing.
        #   2. zero, only ensure sttream start at zero, ignore timestamp jitter.
        #   3. off, disable the time jitter algorithm, like atc.
        # default: full
        time_jitter             full;
    }
}
</code></pre>

<h2>
<a id="user-content-atc" class="anchor" href="#atc" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>ATC</h2>

<p><a href="v1_CN_RTMP-ATC">RTMP ATC</a>开启时，RTMP流分发的时间戳矫正机制变为关闭，不对时间戳做任何处理。</p>