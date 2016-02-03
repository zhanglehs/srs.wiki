<h2>
<a id="user-content-srs-overview" class="anchor" href="#srs-overview" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS Overview</h2>

<p>SRS定位是运营级的互联网直播服务器集群，追求更好的概念完整性和最简单实现的代码。SRS提供了丰富的接入方案将RTMP流接入SRS，包括<a class="internal present" href="/ossrs/srs/wiki/v1_CN_SampleRTMP">推送RTMP到SRS</a>、<a class="internal present" href="/ossrs/srs/wiki/v2_CN_Streamer">推送RTSP/UDP/FLV到SRS</a>、<a class="internal present" href="/ossrs/srs/wiki/v1_CN_Ingest">拉取流到SRS</a>。SRS还支持将接入的RTMP流进行各种变换，譬如<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SampleFFMPEG">将RTMP流转码</a>、<a class="internal present" href="/ossrs/srs/wiki/v1_CN_SampleForward">转发给其他服务器</a>、<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SampleHttpFlv">转封装成HTTP-FLV流</a>、<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SampleHLS">转封装成HLS</a>、<a class="internal present" href="/ossrs/srs/wiki/v2_CN_DeliveryHDS">转封装成HDS</a>、<a class="internal present" href="/ossrs/srs/wiki/v2_CN_DVR">录制成FLV</a>。SRS包含支大规模集群如CDN业务的关键特性，譬如<a class="internal present" href="/ossrs/srs/wiki/v1_CN_SampleRTMPCluster">RTMP多级集群</a>、<a class="internal present" href="/ossrs/srs/wiki/v1_CN_RtmpUrlVhost">VHOST虚拟服务器</a>、<a class="internal present" href="/ossrs/srs/wiki/v1_CN_Reload">无中断服务Reload</a>、<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SampleHttpFlvCluster">HTTP-FLV集群</a>。此外，SRS还提供丰富的应用接口，包括<a class="internal present" href="/ossrs/srs/wiki/v2_CN_HTTPCallback">HTTP回调</a>、<a class="internal present" href="/ossrs/srs/wiki/v2_CN_Security">安全策略Security</a>、<a class="internal present" href="/ossrs/srs/wiki/v2_CN_HTTPApi">HTTP API接口</a>、<a class="internal present" href="/ossrs/srs/wiki/v1_CN_BandwidthTestTool">RTMP测速</a>。</p>

<h2>
<a id="user-content-downloading" class="anchor" href="#downloading" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Downloading</h2>

<p>SRS发布版本提供安装包下载，请访问<a href="http://ossrs.net"><strong>ossrs.net</strong></a>。若您需要自己编译SRS，请参考<a class="internal present" href="/zhanglehs/srs/wiki/v2_CN_Build">编译SRS</a>。</p>

<p>SRS主要运行在Linux系统上，譬如Centos和Ubuntu，包括x86、x86-64、ARM和MIPS。MacOS支持代码编辑和编译。其他Unix-like系统不支持，SRS也不支持Windows系统。SRS的系统偏好主要是由于<a href="https://github.com/winlinvip/state-threads">state-threads</a>导致的，它极大的简化了服务器在复杂协议的处理。</p>

<p>SRS可以在一台服务器上运行集群，或者在多台服务器上也可以运行集群。SRS是单进程模型，不支持多进程；您可以使用<a href="https://github.com/simple-rtmp-server/go-sharp">go-sharp</a>支持HTTP FLV的多进程，以及<a href="https://github.com/simple-rtmp-server/srs-dolphin">srs-dolphin</a>支持RTMP的多进程。</p>

<h2>
<a id="user-content-where-to-go-from-here" class="anchor" href="#where-to-go-from-here" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Where to Go from Here</h2>

<p><strong><em>User Guides:</em></strong></p>

<ul>
<li>
<a href="https://github.com/simple-rtmp-server/srs/tree/2.0release#usage">Quick Start</a>: 使用SRS的主要功能的快速手册。您应该从这个文章入手。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_Product">Why SRS</a>: 为何选择SRS？SRS的路线图？</li>
<li>
<a href="https://github.com/simple-rtmp-server/srs/tree/2.0release#mirrors">GIT Mirrors</a>: SRS在各个主要GIT站点的镜像，代码都是保持同步的。</li>
<li>
<a href="https://github.com/simple-rtmp-server/srs/tree/2.0release#features">Main Features</a>: SRS的功能列表。请注意有些功能只有特定的版本才有。请注意有些功能是实验性的。</li>
<li>
<a href="https://github.com/simple-rtmp-server/srs/tree/2.0release#releases">Releases</a>: SRS目前已经发布的版本。</li>
<li>
<a class="internal present" href="/zhanglehs/srs/wiki/v2_CN_Docs">Docs</a>: SRS的详细文档。</li>
</ul>

<p><strong><em>Deployment Guides:</em></strong></p>

<ul>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_SampleRTMP">Delivery RTMP</a>: 如何部署SRS提供RTMP服务。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SampleHLS">Delivery HLS</a>: 如何部署SRS提供RTMP和HLS服务。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SampleHttpFlv">Delivery HTTP FLV</a>: 如何部署SRS分发FLV流。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_DeliveryHDS">Delivery HDS</a>: 如何部署SRS分发HDS流。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SampleFFMPEG">Transcode</a>: 如何部署SRS对直播流转码。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_SampleForward">Forward</a>: 如何部署SRS转发RTMP流到其他服务器。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SampleRealtime">Low latency</a>: 如何部署SRS为低延迟模式。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_SampleIngest">Ingest</a>: 如何将其他流拉到SRS作为RTMP流。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SampleHTTP">HTTP Server</a>: 如何部署SRS为HTTP服务器。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_SampleDemo">SRS DEMO</a>: 如何启动SRS的DEMO。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_Sample">Projects</a>: 都有谁在使用SRS。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_Setup">Setup</a>: SRS安装和部署摘要。</li>
</ul>

<p><strong><em>Cluster Guides:</em></strong></p>

<ul>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_SampleRTMPCluster">RTMP Cluster</a>: 如何部署RTMP分发集群，譬如CDN支持RTMP分发。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SampleHttpFlvCluster">FLV Cluster</a>: 如何部署HTTP-FLV分发集群，譬如CDN支持HTTP-FLV分发。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_RtmpUrlVhost">VHOST</a>: 如何一个集群支持多个用户，即Vhost。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_Reload">Reload</a>: 如何不中断服务的前提下应用新的配置，即Reload。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_SrsLog">Tracable Log</a>: 如何在集群中追溯错误和日志，基于连接的日志，排错日志。</li>
</ul>

<p><strong><em>Integration Guides:</em></strong></p>

<ul>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_HTTPCallback">HTTP Callback</a>: 使用HTTP回调侦听SRS的事件。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_HTTPApi">HTTP API</a>: 使用SRS的HTTP API获取数据。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v1_CN_BandwidthTestTool">RTMP Bandwidth</a>: 使用SRS测速接口获取带宽数据。</li>
<li>
<a class="internal present" href="/ossrs/srs/wiki/v2_CN_SpecialControl">Special Control</a>: 一些特殊的控制配置。</li>
</ul>

<p><strong><em>Benchmarks:</em></strong></p>

<ul>
<li>
<a href="https://github.com/simple-rtmp-server/srs/tree/2.0release#compare">Compare</a>: SRS和其他服务器的对比。</li>
<li>
<a href="https://github.com/simple-rtmp-server/srs/tree/2.0release#performance">Performance</a>: SRS的性能测试报告。</li>
</ul>