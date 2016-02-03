<h1><a id="user-content-delivery-hls" class="anchor" href="#delivery-hls" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Delivery HLS</h1>

<p>SRS支持HLS/RTMP两种成熟而且广泛应用的流媒体分发方式。</p>

<p>RTMP指Adobe的RTMP(Realtime Message Protocol)，广泛应用于低延时直播，也是编码器和服务器对接的实际标准协议，在PC（Flash）上有最佳观看体验和最佳稳定性。</p>

<p>HLS指Apple的HLS(Http Live Streaming)，本身就是Live（直播）的，不过Vod（点播）也能支持。HLS是Apple平台的标准流媒体协议，和RTMP在PC上一样支持得天衣无缝。</p>

<p>HLS和RTMP两种分发方式，就可以支持所有的终端。RTMP参考<a href="v1_CN_DeliveryRTMP">RTMP分发</a>。</p>

<p>RTMP和HLS的比较参考：<a href="v1_CN_RTMP.PK.HTTP">RTMP PK HLS</a></p>

<p>部署分发HLS的实例，参考：<a href="v2_CN_SampleHLS">Usage: HLS</a></p>

<h2>
<a id="user-content-use-scenario" class="anchor" href="#use-scenario" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Use Scenario</h2>

<p>HLS主要的应用场景包括：</p>

<ul>
<li>跨平台：PC主要的直播方案是RTMP，也有一些库能播放HLS，譬如jwplayer，基于osmf的hls插件也一大堆。所以实际上如果选一种协议能跨PC/Android/IOS，那就是HLS。</li>
<li>IOS上苛刻的稳定性要求：IOS上最稳定的当然是HLS，稳定性不差于RTMP在PC-flash上的表现。</li>
<li>友好的CDN分发方式：目前CDN对于RTMP也是基本协议，但是HLS分发的基础是HTTP，所以CDN的接入和分发会比RTMP更加完善。能在各种CDN之间切换，RTMP也能，只是可能需要对接测试。</li>
<li>简单：HLS作为流媒体协议非常简单，apple支持得也很完善。Android对HLS的支持也会越来越完善。至于DASH/HDS，好像没有什么特别的理由，就像linux已经大行其道而且开放，其他的系统很难再广泛应用。</li>
</ul>

<p>总之，SRS支持HLS主要是作为输出的分发协议，直播以RTMP+HLS分发，满总各种应用场景。点播以HLS为主。</p>

<h2>
<a id="user-content-delivering-streams" class="anchor" href="#delivering-streams" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Delivering Streams</h2>

<p>详见下表：</p>

<table>
<thead>
<tr>
<th>分发</th>
<th>平台</th>
<th>协议</th>
<th>公司</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td>RTMP</td>
<td>Windows Flash</td>
<td>RTMP</td>
<td>Adobe</td>
<td>主流的低延时分发方式，<br>Adobe对RTMP是Flash原生支持方式，<br>FMS（Adobe Media Server前身），<br>就是Flash Media Server的简写，可见Flash播放RTMP是多么“原生”，<br>就像浏览器打开http网页一样“原生”，<br>经测试，Flash播放RTMP流可以10天以上不间断播放。</td>
</tr>
<tr>
<td>HLS</td>
<td>Apple/<br>Android</td>
<td>HTTP</td>
<td>Apple/<br>Google</td>
<td>延时一个切片以上（一般10秒以上），<br>Apple平台上HLS的效果比PC的RTMP还要好，<br>而且Apple所有设备都支持，<br>Android最初不支持HLS，后来也支持了，<br>但测试发现支持得还不如Apple，<br>不过观看是没有问题，稳定性稍差，<br>所以有些公司专门做Android上的流媒体播放器。</td>
</tr>
<tr>
<td>HDS</td>
<td>-</td>
<td>HTTP</td>
<td>Adobe</td>
<td>Adobe自己的HLS，<br>协议方面做得是复杂而且没有什么好处，<br>国内没有什么应用，传说国外有，<br>SRS2已经支持。</td>
</tr>
<tr>
<td><a href="http://en.wikipedia.org/wiki/Dynamic_Adaptive_Streaming_over_HTTP">DASH</a></td>
<td>-</td>
<td>HTTP</td>
<td>-</td>
<td>Dynamic Adaptive Streaming over HTTP (DASH)，<br>一些公司提出的HLS，<br>国内还没有应用，国外据说有用了，<br>nginx-rtmp好像已经支持了，<br>明显这个还不成熟，SRS是不会支持的。</td>
</tr>
</tbody>
</table>

<h2>
<a id="user-content-hls-introduction" class="anchor" href="#hls-introduction" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLS Introduction</h2>

<p>HLS是提供一个m3u8地址，Apple的Safari浏览器直接就能打开m3u8地址，譬如：</p>

<div class="highlight highlight-source-shell"><pre>http://demo.srs.com/live/livestream.m3u8</pre></div>

<p>Android不能直接打开，需要使用html5的video标签，然后在浏览器中打开这个页面即可，譬如：</p>

<div class="highlight highlight-text-html-basic"><pre><span class="pl-c">&lt;!-- livestream.html --&gt;</span>
&lt;<span class="pl-ent">video</span> <span class="pl-e">width</span>=<span class="pl-s"><span class="pl-pds">"</span>640<span class="pl-pds">"</span></span> <span class="pl-e">height</span>=<span class="pl-s"><span class="pl-pds">"</span>360<span class="pl-pds">"</span></span>
        <span class="pl-e">autoplay</span> <span class="pl-e">controls</span> <span class="pl-e">autobuffer</span> 
        <span class="pl-e">src</span>=<span class="pl-s"><span class="pl-pds">"</span>http://demo.srs.com/live/livestream.m3u8<span class="pl-pds">"</span></span>
        <span class="pl-e">type</span>=<span class="pl-s"><span class="pl-pds">"</span>application/vnd.apple.mpegurl<span class="pl-pds">"</span></span>&gt;
&lt;/<span class="pl-ent">video</span>&gt;</pre></div>

<p>HLS的<a href="https://github.com/simple-rtmp-server/srs/blob/master/trunk/doc/hls-m3u8-draft-pantos-http-live-streaming-12.txt">m3u8</a>，是一个ts的列表，也就是告诉浏览器可以播放这些ts文件，譬如：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c">#EXTM3U</span>
<span class="pl-c">#EXT-X-VERSION:3</span>
<span class="pl-c">#EXT-X-MEDIA-SEQUENCE:64</span>
<span class="pl-c">#EXT-X-TARGETDURATION:12</span>
<span class="pl-c">#EXTINF:11.550</span>
livestream-64.ts
<span class="pl-c">#EXTINF:5.250</span>
livestream-65.ts
<span class="pl-c">#EXTINF:7.700</span>
livestream-66.ts
<span class="pl-c">#EXTINF:6.850</span>
livestream-67.ts</pre></div>

<p>有几个关键的参数，这些参数在SRS的配置文件中都有配置项：</p>

<ul>
<li>EXT-X-TARGETDURATION：所有切片的最大时长。有些Apple设备这个参数不正确会无法播放。SRS会自动计算出ts文件的最大时长，然后更新m3u8时会自动更新这个值。用户不必自己配置。</li>
<li>EXTINF：ts切片的实际时长，SRS提供配置项hls_fragment，但实际上的ts时长还受gop影响，详见下面配置HLS的说明。</li>
<li>ts文件的数目：SRS可配置hls_window，指定m3u8中保存多少个切片，SRS会自动清理旧的切片。</li>
<li>livestream-67.ts：SRS会自动维护ts切片的文件名，在编码器重推之后，这个编号会继续增长，保证流的连续性。直到SRS重启，这个编号才重置为0。</li>
</ul>

<p>譬如，每个ts切片为10秒，窗口为60秒，那么m3u8中会保存6个ts切片。</p>

<h2>
<a id="user-content-hls-workflow" class="anchor" href="#hls-workflow" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLS Workflow</h2>

<p>HLS的主要流程是：</p>

<ol>
<li>FFMPEG或FMLE或编码器，推送RTMP流到SRS，编码为H264/AAC（其他编码需要SRS转码）</li>
<li>SRS将RTMP切片成TS，并生成M3U8。若流非H264和AAC，则停止输出HLS（可使用SRS转码到SRS其他vhost或流，然后再切HLS）。</li>
<li>访问m3u8，srs内置的http服务器（或者通用http服务器）提供HTTP服务。</li>
</ol>

<p>注意：SRS只需要在Vhost上配置HLS，会自动根据流的app创建目录，但是配置的hls_path必须自己创建</p>

<h2>
<a id="user-content-hls-config" class="anchor" href="#hls-config" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLS Config</h2>

<p>conf/full.conf中的with-hls.vhost.com是HLS配置的实例，可以拷贝到默认的Vhost，例如：</p>

<div class="highlight highlight-source-shell"><pre>vhost __defaultVhost__ {
    hls {
        <span class="pl-c"># whether the hls is enabled.</span>
        <span class="pl-c"># if off, donot write hls(ts and m3u8) when publish.</span>
        <span class="pl-c"># default: off</span>
        enabled         on<span class="pl-k">;</span>
        <span class="pl-c"># the hls fragment in seconds, the duration of a piece of ts.</span>
        <span class="pl-c"># default: 10</span>
        hls_fragment    10<span class="pl-k">;</span>
        <span class="pl-c"># the hls m3u8 target duration ratio,</span>
        <span class="pl-c">#   EXT-X-TARGETDURATION = hls_td_ratio * hls_fragment // init</span>
        <span class="pl-c">#   EXT-X-TARGETDURATION = max(ts_duration, EXT-X-TARGETDURATION) // for each ts</span>
        <span class="pl-c"># @see https://github.com/simple-rtmp-server/srs/issues/304#issuecomment-74000081</span>
        <span class="pl-c"># default: 1.5</span>
        hls_td_ratio    1.5<span class="pl-k">;</span>
        <span class="pl-c"># the audio overflow ratio.</span>
        <span class="pl-c"># for pure audio, the duration to reap the segment.</span>
        <span class="pl-c"># for example, the hls_fragment is 10s, hsl_aof_ratio is 2.0,</span>
        <span class="pl-c"># the segemnt will reap to 20s for pure audio.</span>
        <span class="pl-c"># default: 2.0</span>
        hls_aof_ratio   2.0<span class="pl-k">;</span>
        <span class="pl-c"># the hls window in seconds, the number of ts in m3u8.</span>
        <span class="pl-c"># default: 60</span>
        hls_window      60<span class="pl-k">;</span>
        <span class="pl-c"># the error strategy. canbe:</span>
        <span class="pl-c">#       ignore, when error ignore and disable hls.</span>
        <span class="pl-c">#       disconnect, when error disconnect the publish connection.</span>
        <span class="pl-c">#       continue, when error ignore and continue output hls.</span>
        <span class="pl-c"># @see https://github.com/simple-rtmp-server/srs/issues/264</span>
        <span class="pl-c"># default: ignore</span>
        hls_on_error    ignore<span class="pl-k">;</span>
        <span class="pl-c"># the hls storage: disk, ram or both.</span>
        <span class="pl-c">#       disk, to write hls m3u8/ts to disk.</span>
        <span class="pl-c">#       ram, serve m3u8/ts in memory, which use embeded http server to delivery.</span>
        <span class="pl-c">#       both, disk and ram.</span>
        <span class="pl-c"># default: disk</span>
        hls_storage     disk<span class="pl-k">;</span>
        <span class="pl-c"># the hls output path.</span>
        <span class="pl-c"># the m3u8 file is configed by hls_path/hls_m3u8_file, the default is:</span>
        <span class="pl-c">#       ./objs/nginx/html/[app]/[stream].m3u8</span>
        <span class="pl-c"># the ts file is configed by hls_path/hls_ts_file, the default is:</span>
        <span class="pl-c">#       ./objs/nginx/html/[app]/[stream]-[seq].ts</span>
        <span class="pl-c"># @remark the hls_path is compatible with srs v1 config.</span>
        <span class="pl-c"># default: ./objs/nginx/html</span>
        hls_path        ./objs/nginx/html<span class="pl-k">;</span>
        <span class="pl-c"># the hls m3u8 file name.</span>
        <span class="pl-c"># we supports some variables to generate the filename.</span>
        <span class="pl-c">#       [vhost], the vhost of stream.</span>
        <span class="pl-c">#       [app], the app of stream.</span>
        <span class="pl-c">#       [stream], the stream name of stream.</span>
        <span class="pl-c"># default: [app]/[stream].m3u8</span>
        hls_m3u8_file   [app]/[stream].m3u8<span class="pl-k">;</span>
        <span class="pl-c"># the hls ts file name.</span>
        <span class="pl-c"># we supports some variables to generate the filename.</span>
        <span class="pl-c">#       [vhost], the vhost of stream.</span>
        <span class="pl-c">#       [app], the app of stream.</span>
        <span class="pl-c">#       [stream], the stream name of stream.</span>
        <span class="pl-c">#       [2006], replace this const to current year.</span>
        <span class="pl-c">#       [01], replace this const to current month.</span>
        <span class="pl-c">#       [02], replace this const to current date.</span>
        <span class="pl-c">#       [15], replace this const to current hour.</span>
        <span class="pl-c">#       [04], repleace this const to current minute.</span>
        <span class="pl-c">#       [05], repleace this const to current second.</span>
        <span class="pl-c">#       [999], repleace this const to current millisecond.</span>
        <span class="pl-c">#       [timestamp],replace this const to current UNIX timestamp in ms.</span>
        <span class="pl-c">#       [seq], the sequence number of ts.</span>
        <span class="pl-c"># @see https://github.com/simple-rtmp-server/srs/wiki/v2_CN_DVR#custom-path</span>
        <span class="pl-c"># @see https://github.com/simple-rtmp-server/srs/wiki/v2_CN_DeliveryHLS#hls-config</span>
        <span class="pl-c"># default: [app]/[stream]-[seq].ts</span>
        hls_ts_file     [app]/[stream]-[seq].ts<span class="pl-k">;</span>
        <span class="pl-c"># the hls entry prefix, which is base url of ts url.</span>
        <span class="pl-c"># if specified, the ts path in m3u8 will be like:</span>
        <span class="pl-c">#         http://your-server/live/livestream-0.ts</span>
        <span class="pl-c">#         http://your-server/live/livestream-1.ts</span>
        <span class="pl-c">#         ...</span>
        <span class="pl-c"># optional, default to empty string.</span>
        hls_entry_prefix http://your-server<span class="pl-k">;</span>
        <span class="pl-c"># the hls mount for hls_storage ram,</span>
        <span class="pl-c"># which use srs embeded http server to delivery HLS,</span>
        <span class="pl-c"># where the mount specifies the HTTP url to mount.</span>
        <span class="pl-c"># @see the mount of http_remux.</span>
        <span class="pl-c"># @remark the hls_mount must endswith .m3u8.</span>
        <span class="pl-c"># default: [vhost]/[app]/[stream].m3u8</span>
        hls_mount       [vhost]/[app]/[stream].m3u8<span class="pl-k">;</span>
        <span class="pl-c"># the default audio codec of hls.</span>
        <span class="pl-c"># when codec changed, write the PAT/PMT table, but maybe ok util next ts.</span>
        <span class="pl-c"># so user can set the default codec for mp3.</span>
        <span class="pl-c"># the available audio codec: </span>
        <span class="pl-c">#       aac, mp3</span>
        <span class="pl-c"># default: aac</span>
        hls_acodec      aac<span class="pl-k">;</span>
        <span class="pl-c"># the default video codec of hls.</span>
        <span class="pl-c"># when codec changed, write the PAT/PMT table, but maybe ok util next ts.</span>
        <span class="pl-c"># so user can set the default codec for pure audio(without video) to vn.</span>
        <span class="pl-c"># the available video codec:</span>
        <span class="pl-c">#       h264, vn</span>
        <span class="pl-c"># default: h264</span>
        hls_vcodec      h264<span class="pl-k">;</span>
        <span class="pl-c"># whether cleanup the old ts files.</span>
        <span class="pl-c"># default: on</span>
        hls_cleanup     on<span class="pl-k">;</span>
        <span class="pl-c"># the timeout in seconds to dispose the hls,</span>
        <span class="pl-c"># dispose is to remove all hls files, m3u8 and ts files.</span>
        <span class="pl-c"># when timeout or server terminate, dispose hls.</span>
        <span class="pl-c"># @remark 0 to disable dispose.</span>
        <span class="pl-c"># default: 0</span>
        hls_dispose     0<span class="pl-k">;</span>
        <span class="pl-c"># the max size to notify hls,</span>
        <span class="pl-c"># to read max bytes from ts of specified cdn network,</span>
        <span class="pl-c"># @remark only used when on_hls_notify is config.</span>
        <span class="pl-c"># default: 64</span>
        hls_nb_notify   64<span class="pl-k">;</span>
        <span class="pl-c"># whether wait keyframe to reap segment,</span>
        <span class="pl-c"># if off, reap segment when duration exceed the fragment,</span>
        <span class="pl-c"># if on, reap segment when duration exceed and got keyframe.</span>
        <span class="pl-c"># default: on</span>
        hls_wait_keyframe       on<span class="pl-k">;</span>

        <span class="pl-c"># on_hls, never config in here, should config in http_hooks.</span>
        <span class="pl-c"># for the hls http callback, @see http_hooks.on_hls of vhost hooks.callback.srs.com</span>
        <span class="pl-c"># @read https://github.com/simple-rtmp-server/srs/wiki/v2_CN_DeliveryHLS#http-callback</span>
        <span class="pl-c"># @read https://github.com/simple-rtmp-server/srs/wiki/v2_CN_DeliveryHLS#http-callback</span>

        <span class="pl-c"># on_hls_notify, never config in here, should config in http_hooks.</span>
        <span class="pl-c"># we support the variables to generate the notify url:</span>
        <span class="pl-c">#       [ts_url], replace with the ts url.</span>
        <span class="pl-c"># for the hls http callback, @see http_hooks.on_hls_notify of vhost hooks.callback.srs.com</span>
        <span class="pl-c"># @read https://github.com/simple-rtmp-server/srs/wiki/v2_CN_DeliveryHLS#on-hls-notify</span>
        <span class="pl-c"># @read https://github.com/simple-rtmp-server/srs/wiki/v2_CN_DeliveryHLS#on-hls-notify</span>
    }
}</pre></div>

<p>其中hls配置就是HLS的配置，主要配置项如下：</p>

<ul>
<li>enabled：是否开启HLS，on/off，默认off。</li>
<li>hls_fragment：秒，指定ts切片的最小长度。实际上ts文件的长度由以下公式决定：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>ts文件时长 = max(hls_fragment, gop_size)
hls_fragment：配置文件中的长度。譬如：5秒。
gop_size：编码器配置的gop的长度，譬如ffmpeg指定fps为20帧/秒，gop为200帧，则gop_size=gop/fps=10秒。
那么，最终ts的时长为max(5, 10) = 10秒。这也是为什么有些流配置了hls_fragment，但是ts时长仍然比这个大的原因。</pre></div>

<ul>
<li>hls_td_ratio：倍数。控制m3u8的EXT-X-TARGETDURATION，参考：<a href="https://github.com/simple-rtmp-server/srs/issues/304#issuecomment-74000081">https://github.com/simple-rtmp-server/srs/issues/304#issuecomment-74000081</a>
</li>
<li>hls_aof_ratio: 倍数。纯音频时，当ts时长超过配置的ls_fragment乘以这个系数时就切割文件。例如，当ls_fragment是10秒，hls_aof_ratio是2.0时，对于纯音频，10s*2.0=20秒时就切割ts文件。</li>
<li>hls_window：秒，指定HLS窗口大小，即m3u8中ts文件的时长之和，超过总时长后，丢弃第一个m3u8中的第一个切片，直到ts的总时长在这个配置项范围之内。即SRS保证下面的公式：</li>
</ul>

<div class="highlight highlight-source-shell"><pre>hls_window <span class="pl-k">&gt;</span>= sum(m3u8中每个ts的时长)</pre></div>

<ul>
<li>hls_storage：存储方式，可以是ram(内存)，disk(磁盘)，both(两者同时支持)。若指定为disk或both，则需要指定hls_path。若指定ram或both，则需要指定hls_mount。具体参考后面的描述。</li>
<li>hls_path：HLS的m3u8和ts文件保存的路径。m3u8和ts文件都保存在这个目录中。</li>
<li>hls_m3u8_file: HLS的m3u8文件名，包含可替换的[vhost],[app]和[stream]变量。</li>
<li>hls_ts_file: HLS的ts文件名，包含可替换的一系列变量，参考<a href="v2_CN_DVR#custom-path">dvr variables</a>，另外，[seq]是ts的seqence number。</li>
</ul>

<div class="highlight highlight-source-shell"><pre>对于RTMP流：rtmp://localhost/live/livestream
HLS配置路径：
        hls_path        /data/nginx/html<span class="pl-k">;</span>
        hls_m3u8_file   [app]/[stream].m3u8<span class="pl-k">;</span>
        hls_ts_file     [app]/[stream]-[seq].ts<span class="pl-k">;</span>
那么会生成以下文件：
/data/nginx/html/live/livestream.m3u8
/data/nginx/html/live/livestream-0.ts
/data/nginx/html/live/livestream-1.ts
/data/nginx/html/live/livestream-2.ts
最后的HLS地址为：http://localhost/live/livestream.m3u8</pre></div>

<ul>
<li>hls_entry_prefix: TS的base url。可选默认为空字符串；非空时加在ts前面作为base url。</li>
</ul>

<pre><code>对于ts切片：live/livestream-0.ts
若配置为：hls_entry_prefix http://your-server;
则最后的TS的URL是：http://your-server/live/livestream-0.ts
</code></pre>

<ul>
<li>hls_mount: 内存HLS的M3u8/ts挂载点，和<code>http_remux</code>的<code>mount</code>含义一样。参考：<a href="v2_CN_DeliveryHttpStream#http-live-stream-config">http_remux</a>。</li>
<li>hls_acodec: 默认的音频编码。当流的编码改变时，会更新PMT/PAT信息；默认是aac，因此默认的PMT/PAT信息是aac；如果流是mp3，那么可以配置这个参数为mp3，避免PMT/PAT改变。</li>
<li>hls_vcodec: 默认的视频编码。当流的编码改变时，会更新PMT/PAT信息；默认是h264。如果是纯音频HLS，可以配置为vn，可以减少SRS检测纯音频的时间，直接进入纯音频模式。</li>
<li>hls_cleanup: 是否删除过期的ts切片，不在hls_window中就是过期。可以关闭清除ts切片，实现时移和存储，使用自己的切片管理系统。</li>
<li>hls_dispose: HLS清理的过期时间（秒），系统重启或者超过这个时间时，清理HLS的所有文件，包括m3u8和ts。默认为0，即不清理。</li>
<li>hls_wait_keyframe: 是否按top切片，即等待到关键帧后开始切片。测试发现OS X和android上可以不用按go切片。</li>
<li>hls_nb_notify: 从notify服务器读取数据的长度。</li>
<li>on_hls: 当切片生成时，回调这个url，使用POST回调。用来和自己的系统集成，譬如实现切片移动等。</li>
<li>on_hls_notify: 当切片生成时，回调这个url，使用GET回调。用来和系统集成，可以使用[ts_url]变量，实现预分发(即下载一次ts片)。</li>
</ul>

<p>部署分发HLS的实例，参考：<a href="v2_CN_SampleHLS">Usage: HLS</a></p>

<h2>
<a id="user-content-http-callback" class="anchor" href="#http-callback" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HTTP Callback</h2>

<p>可以配置<code>on_hls</code>实现回调，应该在<code>http_hooks</code>中配置，而不是在hls中配置。</p>

<p>备注：HLS热备可以基于这个回调实现，参考<a href="https://github.com/simple-rtmp-server/srs/issues/351">#351</a>.</p>

<p>备注：HLS热备必须保证两个服务器的切片<b>完全</b>一样，因为负载均衡器或者边缘可能从两个服务器取切片，必须完全一样。因此在切片上保证两个服务器切片完全一致，是一个非常非常复杂的流媒体问题；但是通过业务系统和回调，通过选择两个服务器的切片的方式，可以做到非常简单可靠的HLS热备系统。</p>

<h2>
<a id="user-content-on-hls-notify" class="anchor" href="#on-hls-notify" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>ON HLS Notify</h2>

<p>可以配置<code>on_hls_notify</code>实现CDN预分发，应该在<code>http_hooks</code>中配置，而不是在hls中配置。</p>

<h2>
<a id="user-content-hlsaudioonly" class="anchor" href="#hlsaudioonly" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLSAudioOnly</h2>

<p>SRS支持分发HLS纯音频流，当RTMP流没有视频，且音频为aac（可以使用转码转为aac，参考<a href="v2_CN_SampleTranscode2HLS">Usage: Transcode2HLS</a>），SRS只切片音频。</p>

<p>若RTMP流中已经有视频和音频，需要支持纯音频HLS流，可以用转码将视频去掉，参考：<a href="v2_CN_FFMPEG#%E7%A6%81%E7%94%A8">转码: 禁用流</a>。然后分发音频流。</p>

<p>分发纯音频流不需要特殊配置，和HLS分发一样，参考：<a href="v2_CN_SampleHLS">Usage: HLS</a></p>

<h2>
<a id="user-content-hls-and-forward" class="anchor" href="#hls-and-forward" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLS and Forward</h2>

<p>Forward的流和普通流不做区分，若forward的流所在的VHOST配置了HLS，一样会应用HLS配置进行切片。</p>

<p>因此，可以对原始流进行Transcode之后，保证流符合h.264/aac的规范，然后forward到多个配置了HLS的VHOST进行切片。支持多个源站的热备。</p>

<h2>
<a id="user-content-hls-and-transcode" class="anchor" href="#hls-and-transcode" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLS and Transcode</h2>

<p>HLS要求RTMP流的编码为h.264+aac/mp3，否则会自动禁用HLS，会出现RTMP流能看HLS流不能看（或者看到的HLS是之前的流）。</p>

<p>Transcode将RTMP流转码后，可以让SRS接入任何编码的RTMP流，然后转换成HLS要求的h.264/aac/mp3编码方式。</p>

<p>配置Transcode时，若需要控制ts长度，需要<a href="http://ffmpeg.org/ffmpeg-codecs.html#Options-7">配置ffmpeg编码的gop</a>，譬如：</p>

<div class="highlight highlight-source-shell"><pre>vhost hls.transcode.vhost.com {
    transcode {
        enabled     on<span class="pl-k">;</span>
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg<span class="pl-k">;</span>
        engine hls {
            enabled         on<span class="pl-k">;</span>
            vfilter {
            }
            vcodec          libx264<span class="pl-k">;</span>
            vbitrate        500<span class="pl-k">;</span>
            vfps            20<span class="pl-k">;</span>
            vwidth          768<span class="pl-k">;</span>
            vheight         320<span class="pl-k">;</span>
            vthreads        2<span class="pl-k">;</span>
            vprofile        baseline<span class="pl-k">;</span>
            vpreset         superfast<span class="pl-k">;</span>
            vparams {
                g           100<span class="pl-k">;</span>
            }
            acodec          libaacplus<span class="pl-k">;</span>
            abitrate        45<span class="pl-k">;</span>
            asample_rate    44100<span class="pl-k">;</span>
            achannels       2<span class="pl-k">;</span>
            aparams {
            }
            output          rtmp://127.0.0.1:[port]/[app]<span class="pl-k">?</span>vhost=[vhost]/[stream]_[engine]<span class="pl-k">;</span>
        }
    }
}</pre></div>

<p>该FFMPEG转码参数，指定gop时长为100/20=5秒，fps帧率（vfps=20），gop帧数（g=100）。</p>

<h2>
<a id="user-content-hls-multiple-bitrate" class="anchor" href="#hls-multiple-bitrate" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLS Multiple Bitrate</h2>

<p>SRS目前不支持HLS自适应码流，需要调研这个功能。</p>

<h2>
<a id="user-content-hls-m3u8-examples" class="anchor" href="#hls-m3u8-examples" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLS M3u8 Examples</h2>

<h3>
<a id="user-content-livem3u8" class="anchor" href="#livem3u8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>live.m3u8</h3>

<p><a href="http://ossrs.net/hls/live.m3u8">http://ossrs.net/hls/live.m3u8</a></p>

<pre><code>#EXTM3U
#EXT-X-VERSION:3
#EXT-X-ALLOW-CACHE:YES
#EXT-X-TARGETDURATION:13
#EXT-X-MEDIA-SEQUENCE:430
#EXTINF:11.800
news-430.ts
#EXTINF:10.120
news-431.ts
#EXTINF:11.160
news-432.ts
</code></pre>

<h3>
<a id="user-content-eventm3u8" class="anchor" href="#eventm3u8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>event.m3u8</h3>

<p><a href="http://ossrs.net/hls/event.m3u8">http://ossrs.net/hls/event.m3u8</a></p>

<pre><code>#EXTM3U
#EXT-X-VERSION:3
#EXT-X-ALLOW-CACHE:YES
#EXT-X-TARGETDURATION:13
#EXT-X-MEDIA-SEQUENCE:430
#EXT-X-PLAYLIST-TYPE:EVENT
#EXTINF:11.800
news-430.ts
#EXTINF:10.120
news-431.ts
#EXTINF:11.160
news-432.ts
</code></pre>

<h3>
<a id="user-content-vodm3u8" class="anchor" href="#vodm3u8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>vod.m3u8</h3>

<p><a href="http://ossrs.net/hls/vod.m3u8">http://ossrs.net/hls/vod.m3u8</a></p>

<pre><code>#EXTM3U
#EXT-X-VERSION:3
#EXT-X-ALLOW-CACHE:YES
#EXT-X-PLAYLIST-TYPE:VOD
#EXT-X-TARGETDURATION:12
#EXTINF:10.120,
livestream-184.ts
#EXTINF:10.029,
livestream-185.ts
#EXTINF:10.206,
livestream-186.ts
#EXTINF:10.160,
livestream-187.ts
#EXTINF:11.360,
livestream-188.ts
#EXTINF:9.782,
livestream-189.ts
#EXT-X-ENDLIST
</code></pre>

<h3>
<a id="user-content-loopm3u8" class="anchor" href="#loopm3u8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>loop.m3u8</h3>

<pre><code>#EXTM3U
#EXT-X-VERSION:3
#EXT-X-ALLOW-CACHE:YES
#EXT-X-TARGETDURATION:13
#EXT-X-MEDIA-SEQUENCE:430
#EXT-X-PLAYLIST-TYPE:VOD
#EXTINF:11.800
news-430.ts
#EXTINF:10.120
news-431.ts
#EXT-X-DISCONTINUITY
#EXTINF:11.952
news-430.ts
#EXTINF:12.640
news-431.ts
#EXTINF:11.160
news-432.ts
#EXT-X-DISCONTINUITY
#EXTINF:11.751
news-430.ts
#EXTINF:2.040
news-431.ts
#EXT-X-ENDLIST
</code></pre>

<h2>
<a id="user-content-hls-in-ram" class="anchor" href="#hls-in-ram" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLS in RAM</h2>

<p>SRS支持内存直接分发HLS，不写入磁盘。参考：<a href="https://github.com/simple-rtmp-server/srs/issues/136">136</a></p>

<p>配置实例，参考<code>conf/ram.hls.conf</code>：</p>

<pre><code>http_server {
    enabled         on;
    listen          8080;
    dir             ./objs/nginx/html;
}
vhost __defaultVhost__ {
    hls {
        enabled         on;
        hls_fragment    10;
        hls_window      60;
        hls_storage     ram;
        hls_mount       /[app]/[stream].m3u8;
    }
}
</code></pre>

<p>必须开启SRS的内置HTTP服务器功能，否则无法分发HLS。</p>

<p>譬如，推流地址：<code>rtmp://192.168.1.173/live/livestream</code>，上面的配置生成的HLS地址是：<code>http://192.168.1.173:8080/live/livestream.m3u8</code></p>

<p>配置项的具体含义参考：<a href="v2_CN_DeliveryHLS#hls-config">Config</a></p>

<h2>
<a id="user-content-srs-how-to-support-hls" class="anchor" href="#srs-how-to-support-hls" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS How to Support HLS</h2>

<p>SRS1的HLS主要参考了nginx-rtmp的HLS实现方式，SRS2已经按照HLS标准规范重新实现。</p>