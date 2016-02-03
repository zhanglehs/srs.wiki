<h1>
<a id="user-content-ingest采集实例" class="anchor" href="#ingest%E9%87%87%E9%9B%86%E5%AE%9E%E4%BE%8B" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Ingest采集实例</h1>

<p>SRS启动后，自动启动Ingest开始采集file/stream/device，并将流推送到SRS。详细规则参考：<a href="v1_CN_Ingest">Ingest</a>，本文列出了具体的部署的实例。</p>

<p><strong>假设服务器的IP是：192.168.1.170</strong></p>

<p><strong>第一步，获取SRS。</strong>详细参考<a href="v1_CN_Git">GIT获取代码</a></p>

<div class="highlight highlight-source-shell"><pre>git clone https://github.com/simple-rtmp-server/srs
<span class="pl-c1">cd</span> simple-rtmp-server/trunk</pre></div>

<p>或者使用git更新已有代码：</p>

<div class="highlight highlight-source-shell"><pre>git pull</pre></div>

<p><strong>第二步，编译SRS。</strong>详细参考<a href="v1_CN_Build">Build</a></p>

<div class="highlight highlight-source-shell"><pre>./configure --disable-all --with-ssl --with-ffmpeg --with-ingest <span class="pl-k">&amp;&amp;</span> make</pre></div>

<p><strong>第三步，编写SRS配置文件。</strong>详细参考<a href="v1_CN_Ingest">Ingest</a></p>

<p>将以下内容保存为文件，譬如<code>conf/ingest.conf</code>，服务器启动时指定该配置文件(srs的conf文件夹有该文件)。</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># conf/ingest.conf</span>
listen              1935<span class="pl-k">;</span>
max_connections     1000<span class="pl-k">;</span>
vhost __defaultVhost__ {
    ingest livestream {
        enabled      on<span class="pl-k">;</span>
        input {
            <span class="pl-c1">type</span>    file<span class="pl-k">;</span>
            url     ./doc/source.200kbps.768x320.flv<span class="pl-k">;</span>
        }
        ffmpeg      ./objs/ffmpeg/bin/ffmpeg<span class="pl-k">;</span>
        engine {
            enabled          off<span class="pl-k">;</span>
            output          rtmp://127.0.0.1:[port]/live<span class="pl-k">?</span>vhost=[vhost]/livestream<span class="pl-k">;</span>
        }
    }
}</pre></div>

<p><strong>第四步，启动SRS。</strong>详细参考<a href="v1_CN_Ingest">Ingest</a></p>

<div class="highlight highlight-source-shell"><pre>./objs/srs -c conf/ingest.conf</pre></div>

<p>涉及的流包括：</p>

<ul>
<li>采集的流：rtmp://192.168.1.170:1935/live/livestream</li>
</ul>

<p><strong>第五步，观看RTMP流。</strong>详细参考<a href="v1_CN_Ingest">Ingest</a></p>

<p>RTMP流地址为：<code>rtmp://192.168.1.170/live/livestream</code></p>

<p>可以使用VLC观看。</p>

<p>或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream&amp;port=1935">srs-player</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>