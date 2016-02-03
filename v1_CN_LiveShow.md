<h1><a id="user-content-liveshow" class="anchor" href="#liveshow" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>LiveShow</h1>

<p>公用机器是SRS提供给所有人使用的服务器。</p>

<h2>
<a id="user-content-srs-website" class="anchor" href="#srs-website" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS Website</h2>

<p>感谢JOHNNY贡献了<a href="http://www.ossrs.net">ossrs.net</a>域名</p>

<h2>
<a id="user-content-virtual-live-stream" class="anchor" href="#virtual-live-stream" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Virtual Live Stream</h2>

<p>大家可以上传电影到SRS服务器，有100GB空间，上传的电影经过转码，我审核通过后，会自动加入播放列表，随机轮流播放。</p>

<p>主要流程：</p>

<ul>
<li>上传： <code>ftp://ftpuser:srs@www.ossrs.net</code> 推荐使用ftp工具上传，编码使用utf-8。</li>
<li>系统自动转码：<a href="http://www.ossrs.net:1971/">SRS使用的转码集群</a> SRS官方服务器的虚拟直播流的转码集群，由<a href="http://chnvideo.com">chnvideo.com</a>供应。</li>
<li>人工审查：<a href="http://www.ossrs.net/srs-preview/">SRS官方视频审查</a> SRS官方服务器的虚拟直播流的审查地址</li>
<li>发布：审查通过后通知我将视频发布到虚拟直播流。</li>
<li>观看：默认直播流在顺序播放完后，会将新的文件加入轮播列表。</li>
</ul>

<p>观看地址：</p>

<ul>
<li><a href="http://182.92.80.26:8085/players/srs_player.html?stream=livestream&amp;autostart=true">源站RTMP</a></li>
<li><a href="http://182.92.80.26:8085/players/jwplayer6.html?stream=livestream&amp;hls_autostart=true&amp;hls_port=80">源站HLS</a></li>
</ul>

<p>感谢<a href="http://verycloud.cn/">verycloud.cn</a>给SRS轮播流提供加速。</p>

<h2>
<a id="user-content-usage-for-public-server" class="anchor" href="#usage-for-public-server" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Usage For Public server</h2>

<p>SRS感谢捐赠，我用这些捐赠购买公网阿里云的虚拟主机。这些机器的用处：</p>

<ul>
<li>大家测试和学习使用</li>
<li>部署SRS的demo环境</li>
<li>做性能测试</li>
<li>自动编译和回归测试</li>
<li>版本发布</li>
<li>发行版本下载</li>
</ul>

<h2>
<a id="user-content-machine-info" class="anchor" href="#machine-info" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Machine Info</h2>

<p>这些机器的列表：</p>

<table>
<thead>
<tr>
<th>供应商</th>
<th>公网IP</th>
<th>地域</th>
<th>开放</th>
<th>带宽</th>
<th>磁盘</th>
<th>链接</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://www.aliyun.com/product/ecs/">阿里云</a></td>
<td>182.92.80.26</td>
<td>北京</td>
<td>开放</td>
<td>5Mbps</td>
<td>100GB</td>
<td><a href="http://182.92.80.26" target="_blank">SRS</a></td>
</tr>
</tbody>
</table>

<h2>
<a id="user-content-srs-config" class="anchor" href="#srs-config" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS Config</h2>

<p>公用机器上配置了默认vhost，有需要可以联系我添加新的vhost。</p>

<pre><code>listen              1935;
http_api {
    enabled         on;
    listen          1985;
}
http_stream {
    enabled         on;
    listen          8080;
    dir             ./objs/nginx/html;
}
vhost __defaultVhost__ {
    hls {
        enabled         on;
        hls_path        ./objs/nginx/html;
        hls_fragment    10;
        hls_window      60;
    }
    ingest livestream {
        enabled      on;
        input {
            type    file;
            url     ./doc/source.200kbps.768x320.flv;
        }
        ffmpeg      ./objs/srs_ingest_flv_ssl;
        engine {
            enabled          off;
            output          rtmp://127.0.0.1:[port]/live?vhost=[vhost]/livestream;
        }
    }
}
</code></pre>

<p>实例流的播放地址：<a href="http://182.92.80.26:8085/players/srs_player.html?vhost=182.92.80.26&amp;stream=livestream&amp;autostart=true">http://182.92.80.26:8085/players/srs_player.html?vhost=182.92.80.26&amp;stream=livestream&amp;autostart=true</a></p>