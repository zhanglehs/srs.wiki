<h1>
<a id="user-content-点播flv流" class="anchor" href="#%E7%82%B9%E6%92%ADflv%E6%B5%81" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>点播FLV流</h1>

<h2>
<a id="user-content-http-vod" class="anchor" href="#http-vod" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HTTP VOD</h2>

<p>推荐以下的方式：</p>

<ul>
<li>点播建议用http分发，http服务器一大堆。
SRS能将直播流录制为flv文件，并且提供了一些工具来支持flv点播流，
但是应该使用其他的HTTP服务器分发flv文件。</li>
<li>总之，srs不支持点播，只支持直播。这是官方回答。</li>
</ul>

<p>点播FLV流的主要流程是：</p>

<ul>
<li>服务器录制直播为FLV文件，或者上传FLV点播文件资源，到SRS的HTTP根目录：<code>objs/nginx/html</code>
</li>
<li>HTTP服务器必须要支持flv的start=offset，譬如nginx的flv模块，或者SRS的实验性HTTP服务器。</li>
<li>使用<code>research/librtmp/objs/srs_flv_injecter</code>将FLV的时间和对于的offset（文件偏移量）写入FLV的metadata。</li>
<li>播放器请求FLV文件，譬如：<code>http://192.168.1.170:8080/sample.flv</code>
</li>
<li>用户点击进度条进行SEEK，譬如SEEK到300秒。</li>
<li>播放器根据inject的时间和offset对应关系找出准确的关键帧的offset。譬如：300秒偏移是<code>6638860</code>
</li>
<li>根据offset发起新请求：<code>http://192.168.1.170:8080/sample.flv?start=6638860</code>
</li>
</ul>

<p>备注：SRS还不支持限速，会以最快的速度将文件发给客户端。
备注：SRS还提供了查看FLV文件内容的工具<code>research/librtmp/objs/srs_flv_parser</code>，可以看到metadata和每个tag信息。</p>

<h2>
<a id="user-content-srs-embeded-http-server" class="anchor" href="#srs-embeded-http-server" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS Embeded HTTP server</h2>

<p>SRS支持http-api，因此也能解析HTTP协议（目前是部分支持），所以也实现了一个简单的HTTP服务器。</p>

<p>SRS的HTTP服务器已经重写，稳定可以商用。</p>

<p>对于一些嵌入式设备，并发也不高时，可以考虑使用SRS的HTTP服务器分发HLS，这样比较简单。</p>

<h2>
<a id="user-content-config" class="anchor" href="#config" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Config</h2>

<p>参考<a href="v2_CN_HTTPServer#config">HTTP Server</a></p>