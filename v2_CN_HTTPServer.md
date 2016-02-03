<h1><a id="user-content-srs-embeded-http-server" class="anchor" href="#srs-embeded-http-server" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS Embeded HTTP Server</h1>

<p>SRS内嵌了一个web服务器，支持api和简单的文件分发。</p>

<p>部署和使用SRS的内嵌http服务器，参考：<a href="v2_CN_SampleHTTP">Usage: HTTP</a></p>

<p>SRS的内置HTTP服务器已经参考GO的HTTP模块重写，满足商用要求，可以当作web服务器使用。参考：<a href="https://github.com/simple-rtmp-server/srs/issues/277">#277</a></p>

<h2>
<a id="user-content-use-scenario" class="anchor" href="#use-scenario" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Use Scenario</h2>

<p>它的定位很简单：智能手机上的摄像头。</p>

<p>Nginx/Apache/lighthttpd等众多HTTP server大佬就是专业的单反，老长老长镜头了。
难道有了单反智能手机上就不能有摄像头？不会吧！而且必须有。所以不是要和nginx拼个你死我活，
定位不一样，就像fms内嵌apache一样（不过fms嵌得很烂），真的有必要而且方便。</p>

<p>为何srs不内嵌一个nginx呢？智能手机上能内嵌一个单反长镜头么？我去，那是怪物吧。
nginx14万行代码，巨大无比，srs才2万行，如何能内嵌呢？最核心的原因是：srs需要提供http的api，
方便外部管理和调用；这点往往都毫无异议，但是提到srs要内嵌web服务器，就都炸开锅啦。
OK，其实就是http的api稍微扩展点，支持读文件后发送给客户端。</p>

<p>srs会一如既往的保持最简单，http的代码不会有多少行，功能不会有几个，就支持简单的文件分发就足够了。可以：</p>

<ul>
<li>只需要部署一个服务器就可以分发RTMP和HLS。</li>
<li>SRS对于HLS/HDS/DASH的支持会更完善。</li>
<li>SRS可以支持点播，动态转封装等。</li>
<li>SRS依然可以用nginx作为反向代理，或者禁用这个选项，使用nginx分发。</li>
</ul>

<p>实际上，RTMP协议本身比HTTP复杂很多，所以st来做http分发，没有任何不可以的地方，更何况只是做部分。所以，淡定～</p>

<h2>
<a id="user-content-config" class="anchor" href="#config" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Config</h2>

<p>需要配置全局的HTTP端口和根目录的路径。</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># embeded http server in srs.</span>
<span class="pl-c"># the http streaming config, for HLS/HDS/DASH/HTTPProgressive</span>
<span class="pl-c"># global config for http streaming, user must config the http section for each vhost.</span>
<span class="pl-c"># the embed http server used to substitute nginx in ./objs/nginx,</span>
<span class="pl-c"># for example, srs runing in arm, can provides RTMP and HTTP service, only with srs installed.</span>
<span class="pl-c"># user can access the http server pages, generally:</span>
<span class="pl-c">#       curl http://192.168.1.170:80/srs.html</span>
<span class="pl-c"># which will show srs version and welcome to srs.</span>
<span class="pl-c"># @remeark, the http embeded stream need to config the vhost, for instance, the __defaultVhost__</span>
<span class="pl-c"># need to open the feature http of vhost.</span>
http_server {
    <span class="pl-c"># whether http streaming service is enabled.</span>
    <span class="pl-c"># default: off</span>
    enabled         on<span class="pl-k">;</span>
    <span class="pl-c"># the http streaming port</span>
    <span class="pl-c"># @remark, if use lower port, for instance 80, user must start srs by root.</span>
    <span class="pl-c"># default: 8080</span>
    listen          8080<span class="pl-k">;</span>
    <span class="pl-c"># the default dir for http root.</span>
    <span class="pl-c"># default: ./objs/nginx/html</span>
    dir             ./objs/nginx/html<span class="pl-k">;</span>
}</pre></div>

<p>同时，vhost上可以指定http配置（虚拟目录和vhost）：</p>

<div class="highlight highlight-source-shell"><pre>vhost your_vhost {
    <span class="pl-c"># http static vhost specified config</span>
    http_static {
        <span class="pl-c"># whether enabled the http static service for vhost.</span>
        <span class="pl-c"># default: off</span>
        enabled     on<span class="pl-k">;</span>
        <span class="pl-c"># the url to mount to, </span>
        <span class="pl-c"># typical mount to [vhost]/</span>
        <span class="pl-c"># the variables:</span>
        <span class="pl-c">#       [vhost] current vhost for http server.</span>
        <span class="pl-c"># @remark the [vhost] is optional, used to mount at specified vhost.</span>
        <span class="pl-c"># @remark the http of __defaultVhost__ will override the http_stream section.</span>
        <span class="pl-c"># for example:</span>
        <span class="pl-c">#       mount to [vhost]/</span>
        <span class="pl-c">#           access by http://ossrs.net:8080/xxx.html</span>
        <span class="pl-c">#       mount to [vhost]/hls</span>
        <span class="pl-c">#           access by http://ossrs.net:8080/hls/xxx.html</span>
        <span class="pl-c">#       mount to /</span>
        <span class="pl-c">#           access by http://ossrs.net:8080/xxx.html</span>
        <span class="pl-c">#           or by http://192.168.1.173:8080/xxx.html</span>
        <span class="pl-c">#       mount to /hls</span>
        <span class="pl-c">#           access by http://ossrs.net:8080/hls/xxx.html</span>
        <span class="pl-c">#           or by http://192.168.1.173:8080/hls/xxx.html</span>
        <span class="pl-c"># default: [vhost]/</span>
        mount       [vhost]/hls<span class="pl-k">;</span>
        <span class="pl-c"># main dir of vhost,</span>
        <span class="pl-c"># to delivery HTTP stream of this vhost.</span>
        <span class="pl-c"># default: ./objs/nginx/html</span>
        dir         ./objs/nginx/html/hls<span class="pl-k">;</span>
    }
}</pre></div>

<p>注意：SRS1中的<code>http_stream</code>在SRS2改名为<code>http_server</code>，全局的server配置，即静态HTTP服务器，可用来分发dvr的HLS/FLV/HDS/MPEG-DASH等。</p>

<p>注意：SRS1中vhost的<code>http</code>在SRS2改名为<code>http_static</code>，和全局的<code>http_server</code>类似用来分发静态的文件。而SRS2新增的功能<code>http_remux</code>，用来动态转封装，将RTMP流转封装为 HTTP Live FLV/Mp3/Aac/Hls/Hds/MPEG-DASH流。</p>

<h2>
<a id="user-content-mime" class="anchor" href="#mime" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>MIME</h2>

<p>支持少量的MIME，见下表。</p>

<table>
<thead>
<tr>
<th>文件扩展名</th>
<th>Content-Type</th>
</tr>
</thead>
<tbody>
<tr>
<td>.ts</td>
<td>Content-Type: video/MP2T;charset=utf-8</td>
</tr>
<tr>
<td>.m3u8</td>
<td>Content-Type: application/x-mpegURL;charset=utf-8</td>
</tr>
<tr>
<td>.json</td>
<td>Content-Type: application/json;charset=utf-8</td>
</tr>
<tr>
<td>.css</td>
<td>Content-Type: text/css;charset=utf-8</td>
</tr>
<tr>
<td>.swf</td>
<td>Content-Type: application/x-shockwave-flash;charset=utf-8</td>
</tr>
<tr>
<td>.js</td>
<td>Content-Type: text/javascript;charset=utf-8</td>
</tr>
<tr>
<td>.xml</td>
<td>Content-Type: text/xml;charset=utf-8</td>
</tr>
<tr>
<td>其他</td>
<td>Content-Type: text/html;charset=utf-8</td>
</tr>
</tbody>
</table>

<h2>
<a id="user-content-method" class="anchor" href="#method" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Method</h2>

<p>支持的Method包括：</p>

<ul>
<li>GET: 下载文件。</li>
</ul>