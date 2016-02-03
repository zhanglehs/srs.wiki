<h1>
<a id="user-content-转码后分发hls部署实例" class="anchor" href="#%E8%BD%AC%E7%A0%81%E5%90%8E%E5%88%86%E5%8F%91hls%E9%83%A8%E7%BD%B2%E5%AE%9E%E4%BE%8B" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>转码后分发HLS部署实例</h1>

<p>HLS需要h.264+aac，若符合这个要求可以按照<a href="v2_CN_DeliveryHLS">Usage: HLS</a>部署，若不符合这个要求则需要转码。</p>

<p>如何知道流是否是h264+aac编码：</p>

<ul>
<li>
<a href="v2_CN_DeliveryHLS">Usage: HLS</a>中的<code>Q&amp;A</code>说明的问题。</li>
<li>看编码器的参数，FMLE可以选视频编码为vp6或者h264，音频一般为mp3/NellyMoser。，所以FMLE肯定推流是不符合要求的。</li>
<li>看SRS的日志，若显示<code>hls only support video h.264/avc codec. ret=601</code>，就明显说明是编码问题。</li>
</ul>

<p>备注：在虚拟机上测试，一路流转码为aac，需要3%CPU，在物理机上可能稍好点。转码的开销比分发要大，实际应用需要考虑这个因素。</p>

<p>分发纯音频流参考：<a href="https://github.com/simple-rtmp-server/srs/wiki/v2_CN_DeliveryHLS#hlsaudioonly">HLS audio only</a></p>

<p><strong>假设服务器的IP是：192.168.1.170</strong></p>

<p><strong>第一步，获取SRS。</strong>详细参考<a href="v1_CN_Git">GIT获取代码</a></p>

<div class="highlight highlight-source-shell"><pre>git clone https://github.com/simple-rtmp-server/srs
<span class="pl-c1">cd</span> simple-rtmp-server/trunk</pre></div>

<p>或者使用git更新已有代码：</p>

<div class="highlight highlight-source-shell"><pre>git pull</pre></div>

<p><strong>第二步，编译SRS。</strong>详细参考<a href="v2_CN_Build">Build</a></p>

<div class="highlight highlight-source-shell"><pre>./configure --disable-all \
    --with-ssl --with-hls --with-nginx \
    --with-ffmpeg --with-transcode <span class="pl-k">&amp;&amp;</span> make</pre></div>

<p><strong>第三步，启动分发hls（m3u8/ts）的nginx。详细参考<a href="v2_CN_DeliveryHLS">HLS分发</a></strong></p>

<div class="highlight highlight-source-shell"><pre>sudo ./objs/nginx/sbin/nginx</pre></div>

<p>备注：为了突出HLS的配置，我们在HLS的实例中没有使用SRS内置的HTTP Server，可以配置几行就可以不用nginx。参考：<a href="v2_CN_SampleHTTP">Usage: HTTP</a></p>

<p>备注：请确定nginx已经启动，可以访问<a href="http://192.168.1.170:8080/nginx.html">nginx</a>，若能看到<code>nginx is ok</code>则没有问题。</p>

<p><strong>第四步，编写SRS配置文件。</strong>详细参考<a href="v2_CN_DeliveryHLS">HLS分发</a></p>

<p>将以下内容保存为文件，譬如<code>conf/transcode2hls.audio.only.conf</code>，服务器启动时指定该配置文件(srs的conf文件夹有该文件)。</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># conf/transcode2hls.audio.only.conf</span>
listen              1935<span class="pl-k">;</span>
max_connections     1000<span class="pl-k">;</span>
vhost __defaultVhost__ {
    hls {
        enabled         on<span class="pl-k">;</span>
        hls_path        ./objs/nginx/html<span class="pl-k">;</span>
        hls_fragment    10<span class="pl-k">;</span>
        hls_window      60<span class="pl-k">;</span>
    }
    transcode {
        enabled     on<span class="pl-k">;</span>
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg<span class="pl-k">;</span>
        engine ff {
            enabled         on<span class="pl-k">;</span>
            vcodec          copy<span class="pl-k">;</span>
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

<p>备注：这个配置使用只转码音频，因为视频是h.264符合要求，若需要全转码，参考[HLS+Transcode][HLS-And-Transcode]</p>

<p><strong>第五步，启动SRS。</strong>详细参考<a href="v2_CN_DeliveryHLS">HLS分发</a></p>

<div class="highlight highlight-source-shell"><pre>./objs/srs -c conf/transcode2hls.audio.only.conf</pre></div>

<p><strong>第六步，启动推流编码器。</strong>详细参考<a href="v2_CN_DeliveryHLS">HLS分发</a></p>

<p>使用FFMPEG命令推流：</p>

<div class="highlight highlight-source-shell"><pre>    <span class="pl-k">for</span><span class="pl-s"><span class="pl-pds">((</span>;;<span class="pl-pds">))</span></span><span class="pl-k">;</span> <span class="pl-k">do</span> \
        ./objs/ffmpeg/bin/ffmpeg -re -i ./doc/source.200kbps.768x320.flv \
        -vcodec copy -acodec copy \
        -f flv -y rtmp://192.168.1.170/live/livestream<span class="pl-k">;</span> \
        sleep 1<span class="pl-k">;</span> \
    <span class="pl-k">done</span></pre></div>

<p>或使用FMLE推流：</p>

<div class="highlight highlight-source-shell"><pre>FMS URL: rtmp://192.168.1.170/live
Stream: livestream</pre></div>

<p>生成的流地址为：</p>

<ul>
<li>RTMP流地址为（FMLE推流无HLS地址）：<code>rtmp://192.168.1.170/live/livestream</code>
</li>
<li>转码后的RTMP流地址为：<code>rtmp://192.168.1.170/live/livestream_ff</code>
</li>
<li>转码后的HLS流地址为： <code>http://192.168.1.170/live/livestream_ff.m3u8</code>
</li>
</ul>

<p>备注：因为FMLE推上来的音频有问题，不是aac，所以srs会报错（当然啦，不然就不用转码了）。这个错误可以忽略，srs是说，rtmp流没有问题，但是无法切片为hls，因为音频编码不对。没有关系，ffmpeg会转码后重新推一路流给srs。</p>

<p>备注：如何只对符合要求的流切hls？可以用vhost。默认的vhost不切hls，将转码后的流推送到另外一个vhost，这个vhost切hls。</p>

<p><strong>第七步，观看RTMP流。</strong>详细参考<a href="v2_CN_DeliveryHLS">HLS分发</a></p>

<p>RTMP流地址为：<code>rtmp://192.168.1.170/live/livestream_ff</code></p>

<p>可以使用VLC观看。</p>

<p>或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream_ff">srs-player-ff</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>

<p><strong>第八步，观看HLS流。</strong>详细参考<a href="v2_CN_DeliveryHLS">HLS分发</a></p>

<p>HLS流地址为： <code>http://192.168.1.170/live/livestream_ff.m3u8</code></p>

<p>可以使用VLC观看。</p>

<p>或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/jwplayer6.html?vhost=__defaultVhost__&amp;hls_autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream_ff&amp;hls_port=8080">jwplayer-ff</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>