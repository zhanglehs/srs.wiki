<h1><a id="user-content-edge-server" class="anchor" href="#edge-server" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Edge Server</h1>

<p>SRS的Edge提供访问时回源机制，在CDN/VDN等流众多的应用场景中有重大意义，
forward/ingest方案会造成大量带宽浪费。同时，SRS的Edge能对接所有的RTMP源站服务器，
不像FMS的Edge只能对接FMS源站（有私有协议）；另外，SRS的Edge支持SRS源站的所有逻辑
（譬如转码，转发，HLS，DVR等等），也就是说可以选择在源站切片HLS，也可以直接在
边缘切片HLS。</p>

<p>备注：Edge一般负载高，SRS支持的并发足够跑满千兆网带宽了。</p>

<p>Edge的主要应用场景：</p>

<ul>
<li>CDN/VDN大规模集群，客户众多流众多需要按需回源。</li>
<li>小规模集群，但是流比较多，需要按需回源。</li>
<li>骨干带宽低，边缘服务器强悍，可以使用多层edge，降低上层BGP带宽。</li>
</ul>

<p>注意：edge可以从源站拉流，也可以将流转发给源站。也就是说，播放edge上的流时，edge会
回源拉流；推流到edge上时，edge会直接将流转发给源站。</p>

<p>注意：若只需要中转流给源站，不必用forward，直接使用edge模式即可。可以直接支持推流
和拉流的中转，简单快捷。Forward应用于目标服务器是多个，譬如将一路流主动送给多路服务
器；edge虽然配置了多台服务器，但是只用了一台，有故障时才切换。</p>

<p>注意：优先使用edge，除非知道必须用forward，才使用forward。</p>

<h2>
<a id="user-content-概念" class="anchor" href="#%E6%A6%82%E5%BF%B5" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>概念</h2>

<p>所谓边缘edge服务器，就是边缘直播缓存服务器，配置时指定为remote模式和origin（指定一
个或多个源站IP），这个边缘edge服务器就是源站的缓存了。</p>

<p>当用户推流到边缘服务器时，边缘直接将流转发给源站。譬如源站在北京BGP机房，湖南有个
电信ADSL用户要推流发布自己的直播流，要是直接推流到北京BGP可能效果不是很好，可以在
湖南电信机房部署一个边缘，用户推流到湖南边缘，边缘转发给北京源站BGP。</p>

<p>当用户播放边缘服务器的流时，边缘服务器看有没有缓存，若缓存了就直接将流发给客户端。
若没有缓存，则发起一路回源链接，从源站取数据源源不断放到自己的缓存队列。也就是说，
多个客户端连接到边缘时，只有一路回源。这种结构在CDN是最典型的部署结构。譬如北京源站，
在全国32个省每个省都部署了10台服务器，一共就有320台边缘，假设每个省1台边缘服务器都有
2000用户观看，那么就有64万用户，每秒钟集群发送640Gbps数据；而回源链接只有320个，
实现了大规模分发。</p>

<p>边缘edge服务器，实际上是解决大并发问题产生的分布式集群结构。SRS的边缘可以指定多个源站，
在源站出现故障时会自动切换到下一个源站，不影响用户观看，具有最佳的容错性，用户完全不会觉察。</p>

<h2>
<a id="user-content-config" class="anchor" href="#config" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Config</h2>

<p>edge属于vhost的配置，将某个vhost配置为edge后，该vhost会回源取流（播放时）或者将流转发
给源站（发布时）。</p>

<div class="highlight highlight-source-shell"><pre>vhost __defaultVhost__ {
    <span class="pl-c"># the mode of vhost, local or remote.</span>
    <span class="pl-c">#       local: vhost is origin vhost, which provides stream source.</span>
    <span class="pl-c">#       remote: vhost is edge vhost, which pull/push to origin.</span>
    <span class="pl-c"># default: local</span>
    mode            remote<span class="pl-k">;</span>
    <span class="pl-c"># for edge(remote mode), user must specifies the origin server</span>
    <span class="pl-c"># format as: &lt;server_name|ip&gt;[:port]</span>
    <span class="pl-c"># @remark user can specifies multiple origin for error backup, by space,</span>
    <span class="pl-c"># for example, 192.168.1.100:1935 192.168.1.101:1935 192.168.1.102:1935</span>
    origin          127.0.0.1:1935 localhost:1935<span class="pl-k">;</span>
    <span class="pl-c"># for edge, whether open the token traverse mode,</span>
    <span class="pl-c"># if token traverse on, all connections of edge will forward to origin to check(auth),</span>
    <span class="pl-c"># it's very important for the edge to do the token auth.</span>
    <span class="pl-c"># the better way is use http callback to do the token auth by the edge,</span>
    <span class="pl-c"># but if user prefer origin check(auth), the token_traverse if better solution.</span>
    <span class="pl-c"># default: off</span>
    token_traverse  off<span class="pl-k">;</span>
    <span class="pl-c"># the vhost to transform for edge,</span>
    <span class="pl-c"># to fetch from the specified vhost at origin,</span>
    <span class="pl-c"># if not specified, use the current vhost of edge in origin, the variable [vhost].</span>
    <span class="pl-c"># default: [vhost]</span>
    vhost           same.edge.srs.com<span class="pl-k">;</span>
}</pre></div>

<p>可配置<code>多个</code>源站，在故障时会切换到下一个源站。</p>

<h2>
<a id="user-content-集群配置" class="anchor" href="#%E9%9B%86%E7%BE%A4%E9%85%8D%E7%BD%AE" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>集群配置</h2>

<p>下面举例说明如何配置一个源站和集群。</p>

<p>源站配置，参考<code>origin.conf</code>：</p>

<div class="highlight highlight-source-shell"><pre>listen              19350<span class="pl-k">;</span>
pid                 objs/origin.pid<span class="pl-k">;</span>
srs_log_file        ./objs/origin.log<span class="pl-k">;</span>
vhost __defaultVhost__ {
}</pre></div>

<p>边缘配置，参考<code>edge.conf</code>：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
pid                 objs/edge.pid<span class="pl-k">;</span>
srs_log_file        ./objs/edge.log<span class="pl-k">;</span>
vhost __defaultVhost__ {
    mode            remote<span class="pl-k">;</span>
    origin          127.0.0.1:19350<span class="pl-k">;</span>
}</pre></div>

<h2>
<a id="user-content-hls边缘" class="anchor" href="#hls%E8%BE%B9%E7%BC%98" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HLS边缘</h2>

<p>Edge指的是RTMP边缘，也就是说，配置为Edge后，流推送到源站（Origin）时，Edge不会切片生成HLS。</p>

<p>HLS切片配置在源站，只有源站会在推流上来就产生HLS切片。边缘只有在访问时才会回源（这个时候
也会生成HLS，但单独访问边缘的HLS是不行的）。</p>

<p>也就是说，HLS的边缘需要使用WEB服务器缓存，譬如nginx反向代理，squid，或者traffic server等。</p>

<h2>
<a id="user-content-下行边缘结构设计" class="anchor" href="#%E4%B8%8B%E8%A1%8C%E8%BE%B9%E7%BC%98%E7%BB%93%E6%9E%84%E8%AE%BE%E8%AE%A1" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>下行边缘结构设计</h2>

<p>下行边缘指的是下行加速边缘，即客户端播放边缘服务器的流，边缘服务器从上层或源站取流。</p>

<p>SRS下行边缘是非常重要的功能，需要考虑以下因素：</p>

<ul>
<li>以后支持多进程时结构变动最小。</li>
<li>和目前所有功能的对接良好。</li>
<li>支持平滑切换，源站和边缘两种角色。</li>
</ul>

<p>权衡后，SRS下行边缘的结构设计如下：</p>

<ul>
<li>客户端连接到SRS</li>
<li>开始播放SRS的流</li>
<li>若流存在则直接播放。</li>
<li>若流不存在，则从源站开始取流。</li>
<li>其他其他流的功能，譬如转码/转发/采集等等。</li>
</ul>

<p>核心原则是：</p>

<ul>
<li>边缘服务器在没有流时，向源站拉取流。</li>
<li>当流建立起来后，边缘完全变成源站服务器，对流的处理逻辑保持一致。</li>
<li>支持回多个源站，错误时切换。这样可以支持上层服务器热备。</li>
</ul>

<p>备注：RTMP多进程（计划中）的核心原则是用多进程作为完全镜像代理，连接到本地的服务器
（源站或边缘），完全不考虑其他业务因素，透明代理。这样可以简单，而且利用多CPU能力。
HTTP多进程是不考虑支持的，用NGINX是最好选择，SRS的HTTP服务器只是用在嵌入式设备中，
没有性能要求的场合。</p>

<h2>
<a id="user-content-上行边缘结构设计" class="anchor" href="#%E4%B8%8A%E8%A1%8C%E8%BE%B9%E7%BC%98%E7%BB%93%E6%9E%84%E8%AE%BE%E8%AE%A1" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>上行边缘结构设计</h2>

<p>上行边缘指的是上行推流加速，客户端推流到边缘服务器，边缘将流转发给源站服务器。</p>

<p>考虑到下行和上行可能同时发生在一台边缘服务器，所以上行边缘只能用最简单的代理方式，
完全将流代理到上层或源站服务器。也就是说，只有在下行边缘时，边缘服务器才会启用其他
的功能，譬如HLS转发等等。</p>

<p>上行边缘主要流程是：</p>

<ul>
<li>客户端连接到SRS</li>
<li>开始推流到SRS。</li>
<li>开始转发到源站服务器。</li>
</ul>

<h2>
<a id="user-content-edgestate" class="anchor" href="#edgestate" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>EdgeState</h2>

<p>边缘的状态图分析如下：</p>

<p><img src="https://camo.githubusercontent.com/b54d2b16fa431c3d42e1fcf277041aa1825e7f4c/687474703a2f2f77696e6c696e7669702e6769746875622e696f2f7372732e72656c656173652f77696b692f696d616765732f656467652d73746174652e6a7067" alt="RTMP-HLS-latency" data-canonical-src="http://winlinvip.github.io/srs.release/wiki/images/edge-state.jpg"></p>

<p>注意：这种细节的文档很难保持不变，以代码为准。</p>

<h2>
<a id="user-content-边缘的难点" class="anchor" href="#%E8%BE%B9%E7%BC%98%E7%9A%84%E9%9A%BE%E7%82%B9" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>边缘的难点</h2>

<p>RTMP边缘对于SRS来讲问题不大，主要是混合了reload和HLS功能的边缘服务器，会是一个难点。</p>

<p>譬如，用户在访问边缘上的HLS流时，是使用nginx反向代理回源，还是使用RTMP回源后在边缘切片？
对于前者，需要部署srs作为RTMP边缘，nginx作为HLS边缘，管理两个服务器自然是比一个要费劲。
若使用后者，即RTMP回源后边缘切片，能节省骨干带宽，只有一路回源，难点在于访问HLS时要发起
RTMP回源连接。</p>

<p>正因为业务逻辑会是边缘服务器的难点，所以SRS对于上行边缘，采取直接代理方式，并没有采取
边缘缓存方式。所谓边缘缓存方式，即推流到边缘时边缘也会当作源站直接缓存（作为源站），
然后转发给源站。边缘缓存方式看起来先进，这个边缘节点不必回源，实际上加大了集群的逻辑难度，
不如直接作为代理方式简单。</p>

<h2>
<a id="user-content-transform-vhost" class="anchor" href="#transform-vhost" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Transform Vhost</h2>

<p>一般CDN都支持上行和下行边缘加速，上行和下行的域名是分开的，譬如上行使用<code>up.srs.com</code>，下行使用<code>down.srs.com</code>，这样可以使用不同的设备组，避免下行影响下行之类。</p>

<p>用户在推流到<code>up.srs.com</code>时，边缘使用edge模式，回源时也是用的<code>up.srs.com</code>，到源站还是<code>up.srs.com</code>，所以播放<code>down.srs.com</code>这个vhost的流时就播放不了用户推的那个流。因此需要edge在回源时transform vhost，也就是转换vhost。</p>

<p>解决方案：在最上层edge，可以配置回源的vhost，默认使用当前的vhost。譬如上行<code>up.srs.com</code>，可以指定回源<code>down.srs.com</code>;配置时指定<code>vhost down.srs.com;</code>就可以了。</p>

<p>具体配置参考上面的Config。</p>