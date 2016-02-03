<h1><a id="user-content-forward-for-small-cluster" class="anchor" href="#forward-for-small-cluster" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Forward For Small Cluster</h1>

<p>srs定位为直播服务器，其中一项重要的功能是forward，即将服务器的流转发到其他服务器。</p>

<p>备注：SRS的边缘RTMP参考<a href="v1_CN_Edge">Edge</a>，支持访问时回源，为大规模并发提供最佳解决方案。</p>

<p>注意：edge可以从源站拉流，也可以将流转发给源站。也就是说，播放edge上的流时，edge会回源拉流；推流到edge上时，edge会直接将流转发给源站。</p>

<p>注意：若只需要中转流给源站，不必用forward，直接使用edge模式即可。可以直接支持推流和拉流的中转，简单快捷。Forward应用于目标服务器是多个，譬如将一路流主动送给多路服务器；edge虽然配置了多台服务器，但是只用了一台，有故障时才切换。</p>

<p>注意：优先使用edge，除非知道必须用forward，才使用forward。</p>

<p>forward本身是用做热备，即用户推一路流上来，可以被SRS转发（或者转码后转发）到多个slave源站，CDN边缘可以回多个slave源，实现故障热备的功能，构建强容错系统。</p>

<p>转发的部署实例参考：<a href="v1_CN_SampleForward">Usage: Forward</a></p>

<h2>
<a id="user-content-keywords" class="anchor" href="#keywords" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Keywords</h2>

<p>为了和edge方式区分，forward定义一次词汇如下：</p>

<ul>
<li>master：主服务器，编码器推流到这个服务器，或者用ingest流到服务器。总之，master就是主服务器，负责转发流给其他服务器。</li>
<li>slave：从服务器，主服务器转发流到这个服务器。</li>
</ul>

<p>如果结合edge集群方式，一般而言master和slave都是origin（源站服务器），edge边缘服务器可以从master或者slave回源取流。</p>

<p>实际上master和slave也可以是edge，但是不推荐，这种组合方式太多了，测试没有办法覆盖到。因此，强烈建议简化服务器的结构，只有origin（源站服务器）才配置转发，edge（边缘服务器）只做边缘。</p>

<h2>
<a id="user-content-for-small-cluster" class="anchor" href="#for-small-cluster" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>For Small Cluster</h2>

<p>forward也可以用作搭建小型集群。架构图如下：</p>

<div class="highlight highlight-source-shell"><pre>                                   +-------------+    +---------------+
                               +--<span class="pl-k">&gt;</span>+ Slave(1935) +-<span class="pl-k">&gt;</span>--+  Player(3000) +
                               <span class="pl-k">|</span>   +-------------+    +---------------+
                               <span class="pl-k">|</span>   +-------------+    +---------------+
                               <span class="pl-k">|</span>--<span class="pl-k">&gt;</span>+ Slave(1936) +-<span class="pl-k">&gt;</span>--+  Player(3000) +
         publish       forward <span class="pl-k">|</span>   +-------------+    +---------------+
+-----------+    +--------+    <span class="pl-k">|</span>     192.168.1.6                       
<span class="pl-k">|</span>  Encoder  +--<span class="pl-k">&gt;</span>-+ Master +--<span class="pl-k">&gt;</span>-<span class="pl-k">|</span>                                       
+-----------+    +--------+    <span class="pl-k">|</span>   +-------------+    +---------------+
 192.168.1.3    192.168.1.5    +--<span class="pl-k">&gt;</span>+ Slave(1935) +-<span class="pl-k">&gt;</span>--+  Player(3000) +
                               <span class="pl-k">|</span>   +-------------+    +---------------+
                               <span class="pl-k">|</span>   +-------------+    +---------------+
                               +--<span class="pl-k">&gt;</span>+ Slave(1936) +-<span class="pl-k">&gt;</span>--+  Player(3000) +
                                   +-------------+    +---------------+
                                     192.168.1.7                          </pre></div>

<p>下面是搭建小型集群的实例。</p>

<h3>
<a id="user-content-encoder编码器" class="anchor" href="#encoder%E7%BC%96%E7%A0%81%E5%99%A8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Encoder编码器</h3>

<p>编码器使用FFMPEG推流。编码参数如下：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-k">for</span><span class="pl-s"><span class="pl-pds">((</span>;;<span class="pl-pds">))</span></span><span class="pl-k">;</span> <span class="pl-k">do</span>\
    ./objs/ffmpeg/bin/ffmpeg \
    -re -i doc/source.200kbps.768x320.flv \
    -vcodec copy -acodec copy \
    -f flv -y rtmp://192.168.1.5:1935/live/livestream<span class="pl-k">;</span> \
<span class="pl-k">done</span></pre></div>

<h3>
<a id="user-content-srs-master-server" class="anchor" href="#srs-master-server" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS-Master Server</h3>

<p>SRS（192.168.1.5）的配置如下：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
pid                 ./objs/srs.pid<span class="pl-k">;</span>
max_connections     10240<span class="pl-k">;</span>
vhost __defaultVhost__ {
    forward         192.168.1.6:1935 192.168.1.6:1936 192.168.1.7:1935 192.168.1.7:1936<span class="pl-k">;</span>
}</pre></div>

<p>源站的流地址播放地址是：<code>rtmp://192.168.1.5/live/livestream</code></p>

<p>将流forward到两个边缘节点上。</p>

<h3>
<a id="user-content-srs-slave-server" class="anchor" href="#srs-slave-server" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS-Slave Server</h3>

<p>Slave节点启动多个SRS的进程，每个进程一个配置文件，侦听不同的端口。</p>

<p>以192.168.1.6的配置为例，需要侦听1935和1936端口。</p>

<p>配置文件<code>srs.1935.conf</code>配置如下：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
pid                 ./objs/srs.1935.pid<span class="pl-k">;</span>
max_connections     10240<span class="pl-k">;</span>
vhost __defaultVhost__ {
}</pre></div>

<p>配置文件<code>srs.1936.conf</code>配置如下：</p>

<div class="highlight highlight-source-shell"><pre>listen              1936<span class="pl-k">;</span>
pid                 ./objs/srs.1936.pid<span class="pl-k">;</span>
max_connections     10240<span class="pl-k">;</span>
vhost __defaultVhost__ {
}</pre></div>

<p>启动两个SRS进程：</p>

<div class="highlight highlight-source-shell"><pre>nohup ./objs/srs -c srs.1935.conf <span class="pl-k">&gt;</span>/dev/null <span class="pl-k">2&gt;&amp;1</span> <span class="pl-k">&amp;</span>
nohup ./objs/srs -c srs.1936.conf <span class="pl-k">&gt;</span>/dev/null <span class="pl-k">2&gt;&amp;1</span> <span class="pl-k">&amp;</span></pre></div>

<p>播放器可以随机播放着两个流：</p>

<ul>
<li><code>rtmp://192.168.1.6:1935/live/livestream</code></li>
<li><code>rtmp://192.168.1.6:1936/live/livestream</code></li>
</ul>

<p>另外一个Slave节点192.168.1.7的配置和192.168.1.6一样。</p>

<h3>
<a id="user-content-stream-in-service" class="anchor" href="#stream-in-service" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Stream in Service</h3>

<p>此架构服务中的流为：</p>

<table>
<thead>
<tr>
<th>流地址</th>
<th>服务器</th>
<th>端口</th>
<th>连接数</th>
</tr>
</thead>
<tbody>
<tr>
<td>rtmp://192.168.1.6:1935/live/livestream</td>
<td>192.168.1.6</td>
<td>1935</td>
<td>3000</td>
</tr>
<tr>
<td>rtmp://192.168.1.6:1936/live/livestream</td>
<td>192.168.1.6</td>
<td>1936</td>
<td>3000</td>
</tr>
<tr>
<td>rtmp://192.168.1.7:1935/live/livestream</td>
<td>192.168.1.7</td>
<td>1935</td>
<td>3000</td>
</tr>
<tr>
<td>rtmp://192.168.1.7:1936/live/livestream</td>
<td>192.168.1.7</td>
<td>1936</td>
<td>3000</td>
</tr>
</tbody>
</table>

<p>这个架构每个节点可以支撑6000个并发，两个节点可以支撑1.2万并发。
还可以加端口，可以支持更多并发。</p>

<h2>
<a id="user-content-forward-vs-edge" class="anchor" href="#forward-vs-edge" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Forward VS Edge</h2>

<p>Forward架构和CDN架构的最大区别在于，CDN属于大规模集群，边缘节点会有成千上万台，源站2台（做热备），还需要有中间层。CDN的客户很多，流也会有很多。所以假若源站将每个流都转发给边缘，会造成巨大的浪费（有很多流只有少数节点需要）。</p>

<p>可见，forward只适用于所有边缘节点都需要所有的流。CDN是某些边缘节点需要某些流。</p>

<p>forward的瓶颈在于流的数目，假设每个SRS只侦听一个端口：</p>

<div class="highlight highlight-source-shell"><pre>系统中流的数目 = 编码器的流数目 × 节点数目 × 端口数目</pre></div>

<p>考虑5个节点，每个节点起4个端口，即有20个SRS边缘。编码器出5路流，则有<code>20 * 5 = 100路流</code>。</p>

<p>同样的架构，对于CDN的边缘节点来讲，系统的流数为<code>用户访问边缘节点的流</code>，假设没有用户访问，系统中就没有流量。某个区域的用户访问某个节点上的流，系统中只有一路流，而不是forward广播式的多路流。</p>

<p>另外，forward需要播放器随机访问多个端口，实现负载均衡，或者播放器访问api服务器，api服务器实现负载均衡，对于CDN来讲也不合适（需要客户改播放器）。</p>

<p>总之，forward适用于小型规模的集群，不适用于CDN大规模集群应用。</p>

<h2>
<a id="user-content-other-use-scenarios" class="anchor" href="#other-use-scenarios" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Other Use Scenarios</h2>

<p>forward还可以结合hls和transcoder功能使用，即在源站将流转码，然后forward到Slave节点，Slave节点支持rtmp同时切HLS。</p>

<p>因为用户推上来的流，或者编码器（譬如FMLE）可能不是h264+aac，需要先转码为h264+aac（可以只转码音频）后才能切片为hls。</p>

<p>需要结合vhost，先将流transcode送到另外一个vhost，这个vhost将流转发到Slave。这样可以只转发转码的流。</p>

<p>参考vhost，hls和transcoder相关wiki。</p>