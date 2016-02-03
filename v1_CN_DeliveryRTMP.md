<h1><a id="user-content-分发rtmp流" class="anchor" href="#%E5%88%86%E5%8F%91rtmp%E6%B5%81" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>分发RTMP流</h1>

<p>SRS（Simple RTMP Server）分发RTMP是核心功能，srs的主要定位就是分发RTMP低延时流媒体，同时支持分发HLS流。</p>

<p>RTMP和HLS的优势参考：<a href="v1_CN_DeliveryHLS">HLS</a></p>

<p>RTMP和HLS的比较参考：<a href="v1_CN_RTMP.PK.HTTP">RTMP PK HLS</a></p>

<p>部署RTMP的实例参考：<a href="v1_CN_SampleRTMP">Usage: RTMP</a></p>

<h2>
<a id="user-content-应用场景" class="anchor" href="#%E5%BA%94%E7%94%A8%E5%9C%BA%E6%99%AF" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>应用场景</h2>

<p>RTMP是PC-flash支持最完善的流分发方式，主要的应用场景包括：</p>

<ul>
<li>无插件流媒体应用：十年前各种浏览器插件大行其道，最后adobe的flash一统天下，现在如何观看视频还需要用户装插件，已经是非常罕见的事情。打开浏览器就能用，不用装插件，这是RTMP的最基本的应用方式。</li>
<li>适配广泛的播放器：如果没有专业的flash开发人员，那么RTMP会是个很好的选择，只要3行代码就能完成一个播放器，和html5的video标签一样方便。HDS/HLS在PC上，都需要库支持，N行代码很麻烦。</li>
<li>苛刻的稳定性支持：RTMP服务器能365x24提供服务，当然http服务器也可以。客户端的稳定性呢？RTMP在flash中连续播放10天没有问题，flash如果播放HTTP流就真的很难讲。如果在PC上需要客户端长时间播放，稳定播放，选择RTMP会是最佳选择。</li>
<li>稳定的较小延迟：RTMP延迟在0.8-3秒，能应用于交互式直播，视频会议，互动式直播等等。如果对延时有一定要求，就不要选择HLS，RTMP回事最佳选择。</li>
<li>通用接入标准：RTMP是编码器到服务器的实际标准协议，所有编码器都支持RTMP推送流。选择RTMP作为直播接入协议，能适配多种编码器，不至于绑定到一种编码器。如果服务器只能接入HTTP FLV流，像某些公司做的私有协议，那么对接通用编码器就有问题。何必闭门造车？！绑定用户的方式在于良好的客户关系和优秀的软件质量，而不是上了贼船就下不了船了。</li>
</ul>

<p>SRS直播将RTMP作为基本协议，以各种方式转码为RTMP后输入到SRS，输出为RTMP和HLS，支持广泛的客户端和各种应用场景。</p>

<p>SRS点播还在计划中，不会使用RTMP作为点播协议，点播还是文件为主，即HTTP协议为主。</p>

<h2>
<a id="user-content-flashrtmp" class="anchor" href="#flashrtmp" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>FlashRTMP</h2>

<p>RTMP最初就是adobe在flash上的协议，flash播放RTMP只需要几行as代码：</p>

<div class="highlight highlight-source-shell"><pre>var conn = new <span class="pl-en">NetConnection</span>();
var stream = new NetStream(conn)<span class="pl-k">;</span>
var video = new <span class="pl-en">Video</span>();
this.addChild(video)<span class="pl-k">;</span>
video.attachNetStream(stream)<span class="pl-k">;</span>
conn.connect(<span class="pl-s"><span class="pl-pds">"</span>rtmp://192.168.1.170/live<span class="pl-pds">"</span></span>)<span class="pl-k">;</span>
stream.play(<span class="pl-s"><span class="pl-pds">"</span>livestream<span class="pl-pds">"</span></span>)<span class="pl-k">;</span></pre></div>

<h2>
<a id="user-content-配置rtmp流" class="anchor" href="#%E9%85%8D%E7%BD%AErtmp%E6%B5%81" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>配置RTMP流</h2>

<p>SRS只需要配置vhost和侦听端口，以及支持的最大连接数，就可以支持RTMP：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
max_connections     1000<span class="pl-k">;</span>
vhost __defaultVhost__ {
}</pre></div>

<p>启动服务器：<code>./objs/srs -c conf/rtmp.conf</code></p>

<h2>
<a id="user-content-推送rtmp流" class="anchor" href="#%E6%8E%A8%E9%80%81rtmp%E6%B5%81" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>推送RTMP流</h2>

<p>可以使用支持RTMP输出的编码器，譬如FMLE。在FMS URL中输入vhost/app，在Stream中输入流名称。譬如：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># 譬如RTMP流：rtmp://192.168.1.170/live/livestream</span>
FMS URL: rtmp://192.168.1.170/live
Stream: livestream</pre></div>

<p>RTMP的URL规则，Vhost规则，参考：<a href="v1_CN_RtmpUrlVhost">RTMP URL&amp;Vhost</a></p>

<p>部署分发RTMP流的实例，参考：<a href="v1_CN_SampleRTMP">Usage: RTMP</a></p>

<p>如下图所示：
<img src="https://camo.githubusercontent.com/9ac258138c0b702225aa3edddd08a4c9d148f36f/687474703a2f2f77696e6c696e7669702e6769746875622e696f2f7372732e72656c656173652f77696b692f696d616765732f464d4c452e706e67" alt="FMLE推流到SRS" data-canonical-src="http://winlinvip.github.io/srs.release/wiki/images/FMLE.png"></p>

<h2>
<a id="user-content-观看rtmp流" class="anchor" href="#%E8%A7%82%E7%9C%8Brtmp%E6%B5%81" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>观看RTMP流</h2>

<p>可以使用支持RTMP流的播放器播放，譬如vlc/flash player，播放地址：<code>rtmp://192.168.1.170/live/livestream</code></p>

<h2>
<a id="user-content-rtmp流的低延时配置" class="anchor" href="#rtmp%E6%B5%81%E7%9A%84%E4%BD%8E%E5%BB%B6%E6%97%B6%E9%85%8D%E7%BD%AE" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>RTMP流的低延时配置</h2>

<p>RTMP流的延时在1-3秒，比HLS的延时更靠谱，低延时的配置参考：<a href="v1_CN_LowLatency">低延时</a></p>