<h1>
<a id="user-content-带宽测试" class="anchor" href="#%E5%B8%A6%E5%AE%BD%E6%B5%8B%E8%AF%95" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>带宽测试</h1>

<p>视频很卡，播放不了，缓冲区突然很大，推流上不来，都有可能是带宽过低，SRS支持测试客户端到服务器的带宽。</p>

<h2>
<a id="user-content-srs配置" class="anchor" href="#srs%E9%85%8D%E7%BD%AE" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS配置</h2>

<p>SRS配置一般是单独加一个vhost支持测速。SRS的配置<code>conf/bandwidth.conf</code>。譬如：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
vhost __defaultVhost__ {
}

vhost bandcheck.srs.com {
    enabled         on<span class="pl-k">;</span>
    chunk_size      65000<span class="pl-k">;</span>
    bandcheck {
        enabled         on<span class="pl-k">;</span>
        key             <span class="pl-s"><span class="pl-pds">"</span>35c9b402c12a7246868752e2878f7e0e<span class="pl-pds">"</span></span><span class="pl-k">;</span>
        interval        30<span class="pl-k">;</span>
        limit_kbps      4000<span class="pl-k">;</span>
    }
}</pre></div>

<p>其中：</p>

<ul>
<li>key：服务器的key，若客户端给出的key和配置的不一致，断开连接。</li>
<li>interval：测速的间隔，单位为秒，可为小数。若连续发起测速，时间间隔小于interval，服务器拒绝连接。</li>
<li>limit_kbps：测速的最大带宽，即可以测出来的最大带宽，防止服务器收到攻击。</li>
</ul>

<p><strong>假设服务器的IP是：192.168.1.170</strong></p>

<h2>
<a id="user-content-flash测速工具" class="anchor" href="#flash%E6%B5%8B%E9%80%9F%E5%B7%A5%E5%85%B7" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Flash测速工具</h2>

<p>启动后用带宽测试客户端就可以查看：<a href="http://winlinvip.github.io/srs.release/trunk/research/players/srs_bwt.html?server=192.168.1.170">http://winlinvip.github.io/srs.release/trunk/research/players/srs_bwt.html?server=192.168.1.170</a></p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>

<p>检测完毕后会提示带宽，譬如：</p>

<div class="highlight highlight-source-shell"><pre>检测结束: 192.168.1.170 上行: 1965 kbps 下行: 3631 kbps 测试时间: 6.0 秒
server:SRS 0.9.156 (github.com/winlinvip/simple-rtmp-server), 
authors:winlin,wenjie.zhao, srs_id:123, srs_pid:32057, ip:192.168.1.170</pre></div>

<h2>
<a id="user-content-测速库" class="anchor" href="#%E6%B5%8B%E9%80%9F%E5%BA%93" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>测速库</h2>

<p>我提供了AS和JS的库，可以直接调用来和服务器测速。</p>

<p>AS的库，直接拷贝文件<code>SrsBandwidth.as</code>到工程，调用即可（参考注释说明）：</p>

<ul>
<li>AS库对象：<a href="https://github.com/simple-rtmp-server/srs/blob/master/trunk/research/players/srs_bwt/src/SrsBandwidth.as">SrsBandwidth.as</a>
</li>
<li>AS调用对象（主对象）：<a href="https://github.com/simple-rtmp-server/srs/blob/master/trunk/research/players/srs_bwt/src/srs_bwt.as">srs_bwt.as</a>，如何调用<code>SrsBandwidth.as</code>的实例。</li>
</ul>

<p>JS的库，需要拷贝<code>srs_bwt.swf</code>和<code>srs.bandwidth.js</code>，调用方法参考js说明：</p>

<ul>
<li>JS库对象：<a href="https://github.com/simple-rtmp-server/srs/blob/master/trunk/research/players/srs_bwt/src/srs.bandwidth.js">srs.bandwidth.js</a>
</li>
<li>JS调用对象（页面）：<a href="https://github.com/simple-rtmp-server/srs/blob/master/trunk/research/players/srs_bwt.html">srs_bwt.html</a>，如何调用<code>srs.bandwidth.js</code>的实例。</li>
</ul>

<p>备注：JS需要调用swf导出的js函数，由Flash发送RTMP包测速，因此js库依赖于as。可以导入Flex工程自己编译，或者使用已经编译好的<a href="https://github.com/simple-rtmp-server/srs/blob/master/trunk/research/players/srs_bwt/release/srs_bwt.swf">srs_bwt.swf</a></p>

<h2>
<a id="user-content-linux工具测速" class="anchor" href="#linux%E5%B7%A5%E5%85%B7%E6%B5%8B%E9%80%9F" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Linux工具测速</h2>

<p>另外，SRS还提供了带宽检测命令行工具：</p>

<div class="highlight highlight-source-shell"><pre>
[winlin@dev6 srs]$ <span class="pl-c1">cd</span> objs/research/librtmp/
[winlin@dev6 librtmp]$ ./srs_bandwidth_check 
RTMP bandwidth check/test with server.
Usage: ./srs_bandwidth_check <span class="pl-k">&lt;</span>rtmp_url<span class="pl-k">&gt;</span>
   rtmp_url     RTMP bandwidth url to check. format: rtmp://server:port/app<span class="pl-k">?</span>key=xxx,vhost=xxx
For example:
   ./srs_bandwidth_check rtmp://127.0.0.1:1935/app<span class="pl-k">?</span>key=35c9b402c12a7246868752e2878f7e0e,vhost=bandcheck.srs.com
   ./srs_bandwidth_check rtmp://127.0.0.1:1935/app<span class="pl-k">?</span>key=35c9b402c12a7246868752e2878f7e0e,vhost=bandcheck.srs.com<span class="pl-k">&gt;</span>/dev/null
@remark, output text to stdout, <span class="pl-k">while</span> json to stderr.</pre></div>

<p>直接执行将打印文本和json信息：</p>

<pre><code>[winlin@dev6 librtmp]$ ./srs_bandwidth_check rtmp://127.0.0.1:1935/app?key=35c9b402c12a7246868752e2878f7e0e,vhost=bandcheck.srs.com
RTMP bandwidth check/test with server.
srs(simple-rtmp-server) client librtmp library.
version: 0.9.158
bandwidth check/test url: rtmp://127.0.0.1:1935/app?key=35c9b402c12a7246868752e2878f7e0e,vhost=bandcheck.srs.com
simple handshake success
connect vhost/app success
bandwidth check/test success

SRS 0.9.158 (github.com/winlinvip/simple-rtmp-server), winlin,wenjie.zhao
127.0.0.1, 0.9.158, srs_pid=15264, srs_id=107
duration: 6395ms(3165+3148)
play: 3578kbps
publish: 4035kbps

terminate with ret=0

{"code":0,
"srs_server":"SRS 0.9.158 (github.com/winlinvip/simple-rtmp-server)", 
"srs_primary_authors":"winlin,wenjie.zhao", 
"srs_server_ip":"127.0.0.1", 
"srs_version":"0.9.158", 
"srs_pid":15264, 
"srs_id":107, 
"duration":6395, 
"play_duration":3165, 
"play_kbps":3148, 
"publish_kbps":3578}
</code></pre>

<p>可以只打印json信息，将stdout定向到/dev/null：</p>

<pre><code>[winlin@dev6 librtmp]$ ./srs_bandwidth_check rtmp://127.0.0.1:1935/app?key=35c9b402c12a7246868752e2878f7e0e,vhost=bandcheck.srs.com&gt;/dev/null 
{"code":0,
"srs_server":"SRS 0.9.158 (github.com/winlinvip/simple-rtmp-server)", 
"srs_primary_authors":"winlin,wenjie.zhao", 
"srs_server_ip":"127.0.0.1", 
"srs_version":"0.9.158", 
"srs_pid":15264, 
"srs_id":109, 
"duration":6354, 
"play_duration":3092, 
"play_kbps":3177, 
"publish_kbps":3662}
</code></pre>