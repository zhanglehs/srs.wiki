<h1>
<a id="user-content-srs-http服务部署实例" class="anchor" href="#srs-http%E6%9C%8D%E5%8A%A1%E9%83%A8%E7%BD%B2%E5%AE%9E%E4%BE%8B" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS-HTTP服务部署实例</h1>

<p>SRS内嵌了http服务器，支持分发hls流和文件。</p>

<p>注意：SRS内嵌的HTTP服务器是实验性的，不推荐使用。</p>

<p>以分发HLS为例，使用SRS分发RTMP和HLS流，不依赖于外部服务器。</p>

<p><strong>假设服务器的IP是：192.168.1.170</strong></p>

<p><strong>第一步，获取SRS。</strong>详细参考<a href="v1_CN_Git">GIT获取代码</a></p>

<div class="highlight highlight-source-shell"><pre>git clone https://github.com/simple-rtmp-server/srs
<span class="pl-c1">cd</span> simple-rtmp-server/trunk</pre></div>

<p>或者使用git更新已有代码：</p>

<div class="highlight highlight-source-shell"><pre>git pull</pre></div>

<p><strong>第二步，编译SRS。</strong>详细参考[Build]Build]</p>

<div class="highlight highlight-source-shell"><pre>./configure --disable-all --with-hls --with-ssl --with-http-server <span class="pl-k">&amp;&amp;</span> make</pre></div>

<p><strong>第三步，编写SRS配置文件。</strong>详细参考[HLS分发]HLS]和<a href="v2_CN_HTTPServer">HTTP服务器</a></p>

<p>将以下内容保存为文件，譬如<code>conf/http.hls.conf</code>，服务器启动时指定该配置文件(srs的conf文件夹有该文件)。</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># conf/http.hls.conf</span>
listen              1935<span class="pl-k">;</span>
max_connections     1000<span class="pl-k">;</span>
http_server {
    enabled         on<span class="pl-k">;</span>
    listen          8080<span class="pl-k">;</span>
    dir             ./objs/nginx/html<span class="pl-k">;</span>
}
vhost __defaultVhost__ {
    hls {
        enabled         on<span class="pl-k">;</span>
        hls_path        ./objs/nginx/html<span class="pl-k">;</span>
        hls_fragment    10<span class="pl-k">;</span>
        hls_window      60<span class="pl-k">;</span>
    }
}</pre></div>

<p>备注：hls_path必须存在，srs只会自动创建${hls_path}下的app的目录。参考：<a href="v2_CN_DeliveryHLS">HLS分发: HLS流程</a></p>

<p><strong>第四步，启动SRS。</strong>详细参考<a href="v2_CN_DeliveryHLS">HLS分发</a>和<a href="v2_CN_HTTPServer">HTTP服务器</a></p>

<div class="highlight highlight-source-shell"><pre>./objs/srs -c conf/http.hls.conf</pre></div>

<p>备注：请确定srs-http-server已经启动，可以访问<a href="http://192.168.1.170:8080/nginx.html">nginx</a>，若能看到<code>nginx is ok</code>则没有问题。</p>

<p>备注：实际上提供服务的是SRS，可以看到响应头是<code>Server: SRS/0.9.51</code>之类。</p>

<p><strong>第五步，启动推流编码器。</strong>详细参考<a href="v2_CN_DeliveryHLS">HLS分发</a></p>

<p>使用FFMPEG命令推流：</p>

<div class="highlight highlight-source-shell"><pre>    <span class="pl-k">for</span><span class="pl-s"><span class="pl-pds">((</span>;;<span class="pl-pds">))</span></span><span class="pl-k">;</span> <span class="pl-k">do</span> \
        ./objs/ffmpeg/bin/ffmpeg -re -i ./doc/source.200kbps.768x320.flv \
        -vcodec copy -acodec copy \
        -f flv -y rtmp://192.168.1.170/live/livestream<span class="pl-k">;</span> \
        sleep 1<span class="pl-k">;</span> \
    <span class="pl-k">done</span></pre></div>

<p>或使用支持h.264+aac的FMLE推流（若不支持h.264+aac，则可以使用srs转码，参考<a href="v2_CN_SampleTranscode2HLS">Transcode2HLS</a>）：</p>

<div class="highlight highlight-source-shell"><pre>FMS URL: rtmp://192.168.1.170/live
Stream: livestream</pre></div>

<p>生成的流地址为：</p>

<ul>
<li>RTMP流地址为：<code>rtmp://192.168.1.170/live/livestream</code>
</li>
<li>HLS流地址为： <code>http://192.168.1.170:8080/live/livestream.m3u8</code>
</li>
</ul>

<p><strong>第六步，观看RTMP流。</strong>详细参考<a href="v2_CN_DeliveryHLS">HLS分发</a></p>

<p>RTMP流地址为：<code>rtmp://192.168.1.170/live/livestream</code></p>

<p>可以使用VLC观看。</p>

<p>或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream&amp;port=1935">srs-player</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>

<p><strong>第七步，观看HLS流。</strong>详细参考<a href="v2_CN_DeliveryHLS">HLS分发</a></p>

<p>HLS流地址为： <code>http://192.168.1.170:8080/live/livestream.m3u8</code></p>

<p>可以使用VLC观看。</p>

<p>或者使用在线SRS播放器播放：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_player.html?vhost=__defaultVhost__&amp;autostart=true&amp;server=192.168.1.170&amp;app=live&amp;stream=livestream&amp;port=1935">srs-player</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>

<p>注意：VLC无法观看纯音频流，jwplayer可以观看。</p>

<p>分发纯音频流参考：<a href="https://github.com/simple-rtmp-server/srs/wiki/v2_CN_DeliveryHLS#hlsaudioonly">HLS audio only</a></p>

<h2>
<a id="user-content-qa" class="anchor" href="#qa" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Q&amp;A</h2>

<p><strong>RTMP流能看，HLS看不了</strong></p>

<ul>
<li>确认srs-http-server启动并且可以访问：<code>nginx is ok</code>页面能访问。</li>
<li>确认m3u8文件能下载：浏览器打开<code>http://192.168.1.170:8080/live/livestream.m3u8</code>，ip地址换成你服务器的IP地址。</li>
<li>若m3u8能下载，可能是jwplayer的问题，使用vlc播放地址：<code>http://192.168.1.170:8080/live/livestream.m3u8</code>，ip地址换成你服务器的IP地址。</li>
<li>若VLC不能播放，将m3u8下载后，用文本编辑器打开，将m3u8文件内容发到QQ群中，或者贴到issue中。寻求帮助。</li>
<li>还有可能是编码问题，参考下面的“RTMP流和HLS流内容不一致”</li>
</ul>

<p><strong>RTMP流内容和HLS流内容不一致</strong></p>

<ul>
<li>一般这种问题出现在使用上面的例子推流，然后换成别的编码器推流，或者换个文件推流。</li>
<li>可能是流的编码不对（推流时使用FMLE），HLS需要h.264+aac，需要转码，参考只转码音频<a href="v2_CN_SampleTranscode2HLS">Transcode2HLS</a>或者全转码[HLS+Transcode][HLS-And-Transcode]</li>
</ul>