<h1><a id="user-content-httpcallback" class="anchor" href="#httpcallback" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HTTPCallback</h1>

<p>SRS不支持服务器脚本（参考：<a href="v1_CN_ServerSideScript">服务器端脚本</a>），服务器端定制有一个重要的替代功能，就是HTTP回调。譬如当客户端连接到SRS时，回调指定的http地址，这样可以实现验证功能。</p>

<p>关于Token认证，即基于http回调的认证，参考：<a href="v1_CN_DRM#token-authentication">Token Authentication</a></p>

<h2>
<a id="user-content-compile" class="anchor" href="#compile" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Compile</h2>

<p>HttpCallback的编译选项为<code>--with-http-callback</code>，关闭HttpCallback的选项为<code>--without-http-callback</code>。</p>

<p>参考：<a href="v2_CN_Build">Build</a></p>

<h2>
<a id="user-content-config-srs" class="anchor" href="#config-srs" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Config SRS</h2>

<p>http hooks的配置如下：</p>

<div class="highlight highlight-source-shell"><pre>vhost your_vhost {
    http_hooks {
        <span class="pl-c"># whether the http hooks enalbe.</span>
        <span class="pl-c"># default off.</span>
        enabled         on<span class="pl-k">;</span>
        <span class="pl-c"># when client connect to vhost/app, call the hook,</span>
        <span class="pl-c"># the request in the POST data string is a object encode by json:</span>
        <span class="pl-c">#       {</span>
        <span class="pl-c">#           "action": "on_connect",</span>
        <span class="pl-c">#           "client_id": 1985,</span>
        <span class="pl-c">#           "ip": "192.168.1.10", "vhost": "video.test.com", "app": "live",</span>
        <span class="pl-c">#           "tcUrl": "rtmp://video.test.com/live?key=d2fa801d08e3f90ed1e1670e6e52651a",</span>
        <span class="pl-c">#           "pageUrl": "http://www.test.com/live.html"</span>
        <span class="pl-c">#       }</span>
        <span class="pl-c"># if valid, the hook must return HTTP code 200(Stauts OK) and response</span>
        <span class="pl-c"># an int value specifies the error code(0 corresponding to success):</span>
        <span class="pl-c">#       0</span>
        <span class="pl-c"># support multiple api hooks, format:</span>
        <span class="pl-c">#       on_connect http://xxx/api0 http://xxx/api1 http://xxx/apiN</span>
        on_connect      http://127.0.0.1:8085/api/v1/clients http://localhost:8085/api/v1/clients<span class="pl-k">;</span>
        <span class="pl-c"># when client close/disconnect to vhost/app/stream, call the hook,</span>
        <span class="pl-c"># the request in the POST data string is a object encode by json:</span>
        <span class="pl-c">#       {</span>
        <span class="pl-c">#           "action": "on_close",</span>
        <span class="pl-c">#           "client_id": 1985,</span>
        <span class="pl-c">#           "ip": "192.168.1.10", "vhost": "video.test.com", "app": "live"</span>
        <span class="pl-c">#       }</span>
        <span class="pl-c"># if valid, the hook must return HTTP code 200(Stauts OK) and response</span>
        <span class="pl-c"># an int value specifies the error code(0 corresponding to success):</span>
        <span class="pl-c">#       0</span>
        <span class="pl-c"># support multiple api hooks, format:</span>
        <span class="pl-c">#       on_close http://xxx/api0 http://xxx/api1 http://xxx/apiN</span>
        on_close        http://127.0.0.1:8085/api/v1/clients http://localhost:8085/api/v1/clients<span class="pl-k">;</span>
        <span class="pl-c"># when client(encoder) publish to vhost/app/stream, call the hook,</span>
        <span class="pl-c"># the request in the POST data string is a object encode by json:</span>
        <span class="pl-c">#       {</span>
        <span class="pl-c">#           "action": "on_publish",</span>
        <span class="pl-c">#           "client_id": 1985,</span>
        <span class="pl-c">#           "ip": "192.168.1.10", "vhost": "video.test.com", "app": "live",</span>
        <span class="pl-c">#           "stream": "livestream"</span>
        <span class="pl-c">#       }</span>
        <span class="pl-c"># if valid, the hook must return HTTP code 200(Stauts OK) and response</span>
        <span class="pl-c"># an int value specifies the error code(0 corresponding to success):</span>
        <span class="pl-c">#       0</span>
        <span class="pl-c"># support multiple api hooks, format:</span>
        <span class="pl-c">#       on_publish http://xxx/api0 http://xxx/api1 http://xxx/apiN</span>
        on_publish      http://127.0.0.1:8085/api/v1/streams http://localhost:8085/api/v1/streams<span class="pl-k">;</span>
        <span class="pl-c"># when client(encoder) stop publish to vhost/app/stream, call the hook,</span>
        <span class="pl-c"># the request in the POST data string is a object encode by json:</span>
        <span class="pl-c">#       {</span>
        <span class="pl-c">#           "action": "on_unpublish",</span>
        <span class="pl-c">#           "client_id": 1985,</span>
        <span class="pl-c">#           "ip": "192.168.1.10", "vhost": "video.test.com", "app": "live",</span>
        <span class="pl-c">#           "stream": "livestream"</span>
        <span class="pl-c">#       }</span>
        <span class="pl-c"># if valid, the hook must return HTTP code 200(Stauts OK) and response</span>
        <span class="pl-c"># an int value specifies the error code(0 corresponding to success):</span>
        <span class="pl-c">#       0</span>
        <span class="pl-c"># support multiple api hooks, format:</span>
        <span class="pl-c">#       on_unpublish http://xxx/api0 http://xxx/api1 http://xxx/apiN</span>
        on_unpublish    http://127.0.0.1:8085/api/v1/streams http://localhost:8085/api/v1/streams<span class="pl-k">;</span>
        <span class="pl-c"># when client start to play vhost/app/stream, call the hook,</span>
        <span class="pl-c"># the request in the POST data string is a object encode by json:</span>
        <span class="pl-c">#       {</span>
        <span class="pl-c">#           "action": "on_play",</span>
        <span class="pl-c">#           "client_id": 1985,</span>
        <span class="pl-c">#           "ip": "192.168.1.10", "vhost": "video.test.com", "app": "live",</span>
        <span class="pl-c">#           "stream": "livestream",</span>
        <span class="pl-c">#           "pageUrl": "http://www.test.com/live.html"</span>
        <span class="pl-c">#       }</span>
        <span class="pl-c"># if valid, the hook must return HTTP code 200(Stauts OK) and response</span>
        <span class="pl-c"># an int value specifies the error code(0 corresponding to success):</span>
        <span class="pl-c">#       0</span>
        <span class="pl-c"># support multiple api hooks, format:</span>
        <span class="pl-c">#       on_play http://xxx/api0 http://xxx/api1 http://xxx/apiN</span>
        on_play         http://127.0.0.1:8085/api/v1/sessions http://localhost:8085/api/v1/sessions<span class="pl-k">;</span>
        <span class="pl-c"># when client stop to play vhost/app/stream, call the hook,</span>
        <span class="pl-c"># the request in the POST data string is a object encode by json:</span>
        <span class="pl-c">#       {</span>
        <span class="pl-c">#           "action": "on_stop",</span>
        <span class="pl-c">#           "client_id": 1985,</span>
        <span class="pl-c">#           "ip": "192.168.1.10", "vhost": "video.test.com", "app": "live",</span>
        <span class="pl-c">#           "stream": "livestream"</span>
        <span class="pl-c">#       }</span>
        <span class="pl-c"># if valid, the hook must return HTTP code 200(Stauts OK) and response</span>
        <span class="pl-c"># an int value specifies the error code(0 corresponding to success):</span>
        <span class="pl-c">#       0</span>
        <span class="pl-c"># support multiple api hooks, format:</span>
        <span class="pl-c">#       on_stop http://xxx/api0 http://xxx/api1 http://xxx/apiN</span>
        on_stop         http://127.0.0.1:8085/api/v1/sessions http://localhost:8085/api/v1/sessions<span class="pl-k">;</span>
        <span class="pl-c"># when srs reap a dvr file, call the hook,</span>
        <span class="pl-c"># the request in the POST data string is a object encode by json:</span>
        <span class="pl-c">#       {</span>
        <span class="pl-c">#           "action": "on_dvr",</span>
        <span class="pl-c">#           "client_id": 1985,</span>
        <span class="pl-c">#           "ip": "192.168.1.10", "vhost": "video.test.com", "app": "live",</span>
        <span class="pl-c">#           "stream": "livestream",</span>
        <span class="pl-c">#           "cwd": "/usr/local/srs",</span>
        <span class="pl-c">#           "file": "./objs/nginx/html/live/livestream.1420254068776.flv"</span>
        <span class="pl-c">#       }</span>
        <span class="pl-c"># if valid, the hook must return HTTP code 200(Stauts OK) and response</span>
        <span class="pl-c"># an int value specifies the error code(0 corresponding to success):</span>
        <span class="pl-c">#       0</span>
        on_dvr          http://127.0.0.1:8085/api/v1/dvrs http://localhost:8085/api/v1/dvrs<span class="pl-k">;</span>
    }
}</pre></div>

<p>备注：可以参考conf/full.conf配置文件中的hooks.callback.vhost.com实例。</p>

<h2>
<a id="user-content-http-callback-events" class="anchor" href="#http-callback-events" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HTTP callback events</h2>

<p>SRS的回调事件包括：</p>

<table>
<thead>
<tr>
<th>事件</th>
<th>数据</th>
<th>说明</th>
</tr>
</thead>
<tbody>
<tr>
<td>on_connect</td>
<td>{<br> "action": "on_connect",<br> "client_id": 1985,<br> "ip": "192.168.1.10", <br> "vhost": "video.test.com", <br> "app": "live",<br> "tcUrl": "rtmp://x/x?key=xxx",<br> "pageUrl": "http://x/x.html"<br> }</td>
<td>当客户端连接到指定的vhost和app时</td>
</tr>
<tr>
<td>on_close</td>
<td>{<br> "action": "on_close",<br> "client_id": 1985,<br> "ip": "192.168.1.10", <br> "vhost": "video.test.com", <br> "app": "live", <br> "send_bytes": 10240, <br> "recv_bytes": 10240 <br> }</td>
<td>当客户端关闭连接，或者SRS主动关闭连接时</td>
</tr>
<tr>
<td>on_publish</td>
<td>{<br> "action": "on_publish",<br> "client_id": 1985,<br> "ip": "192.168.1.10", <br> "vhost": "video.test.com", <br> "app": "live",<br> "tcUrl": "rtmp://x/x?key=xxx",<br> "stream": "livestream"<br> }</td>
<td>当客户端发布流时，譬如flash/FMLE方式推流到服务器</td>
</tr>
<tr>
<td>on_unpublish</td>
<td>{<br> "action": "on_unpublish",<br> "client_id": 1985,<br> "ip": "192.168.1.10", <br> "vhost": "video.test.com", <br> "app": "live",<br> "stream": "livestream"<br> }</td>
<td>当客户端停止发布流时</td>
</tr>
<tr>
<td>on_play</td>
<td>{<br> "action": "on_play",<br> "client_id": 1985,<br> "ip": "192.168.1.10", <br> "vhost": "video.test.com", <br> "app": "live",<br> "stream": "livestream",<br> "pageUrl": "<a href="http://www.test.com/live.html">http://www.test.com/live.html</a>"<br> }</td>
<td>当客户端开始播放流时</td>
</tr>
<tr>
<td>on_stop</td>
<td>{<br> "action": "on_stop",<br> "client_id": 1985,<br> "ip": "192.168.1.10", <br> "vhost": "video.test.com", <br> "app": "live",<br> "stream": "livestream"<br> }</td>
<td>当客户端停止播放时。备注：停止播放可能不会关闭连接，还能再继续播放。</td>
</tr>
<tr>
<td>on_dvr</td>
<td>{<br> "action": "on_dvr",<br> "client_id": 1985,<br> "ip": "192.168.1.10", <br> "vhost": "video.test.com", <br> "app": "live",<br> "stream": "livestream",<br> "cwd": "/opt",<br> "file": "./l.xxx.flv"<br> }</td>
<td>当DVR录制关闭一个flv文件时</td>
</tr>
</tbody>
</table>

<p>其中，</p>

<ul>
<li>事件：发生该事件时，即回调指定的HTTP地址。</li>
<li>HTTP地址：可以支持多个，以空格分隔，SRS会依次回调这些接口。</li>
<li>数据：SRS将数据POST到HTTP接口。</li>
<li>返回值：SRS要求HTTP服务器返回HTTP200并且response内容为整数错误码（0表示成功），其他错误码会断开客户端连接。</li>
</ul>

<h2>
<a id="user-content-默认的http服务器" class="anchor" href="#%E9%BB%98%E8%AE%A4%E7%9A%84http%E6%9C%8D%E5%8A%A1%E5%99%A8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>默认的HTTP服务器</h2>

<p>SRS自带了一个默认的处理HTTP Callback的服务器，启动时需要指定端口，譬如8085端口。</p>

<p>启动方法：<code>python research/api-server/server.py 8085</code></p>

<p>启动日志如下：</p>

<div class="highlight highlight-source-shell"><pre>[winlin@dev6 srs]$ python research/api-server/server.py 8085
[2014-02-27 09:42:25][trace] api server listen at port: 8085, static_dir: /home/winlin/git/simple-rtmp-server/trunk/research/api-server/static-dir
[2014-02-27 09:42:25][trace] start cherrypy server
[27/Feb/2014:09:42:25] ENGINE Listening <span class="pl-k">for</span> SIGHUP.
[27/Feb/2014:09:42:25] ENGINE Listening <span class="pl-k">for</span> SIGTERM.
[27/Feb/2014:09:42:25] ENGINE Listening <span class="pl-k">for</span> SIGUSR1.
[27/Feb/2014:09:42:25] ENGINE Bus STARTING
[27/Feb/2014:09:42:25] ENGINE Started monitor thread <span class="pl-s"><span class="pl-pds">'</span>_TimeoutMonitor<span class="pl-pds">'</span></span>.
[27/Feb/2014:09:42:25] ENGINE Started monitor thread <span class="pl-s"><span class="pl-pds">'</span>Autoreloader<span class="pl-pds">'</span></span>.
[27/Feb/2014:09:42:25] ENGINE Serving on 0.0.0.0:8085
[27/Feb/2014:09:42:25] ENGINE Bus STARTED</pre></div>

<h2>
<a id="user-content-推流和播放" class="anchor" href="#%E6%8E%A8%E6%B5%81%E5%92%8C%E6%92%AD%E6%94%BE" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>推流和播放</h2>

<p>推流到SRS时，会调用HTTP接口：</p>

<div class="highlight highlight-source-shell"><pre>[2014-02-27 09:41:33][trace] post to clients, req={<span class="pl-s"><span class="pl-pds">"</span>action<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>on_connect<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>client_id<span class="pl-pds">"</span></span>:4,<span class="pl-s"><span class="pl-pds">"</span>ip<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>192.168.1.179<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>vhost<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>__defaultVhost__<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>app<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>live<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>pageUrl<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span><span class="pl-pds">"</span></span>}
[2014-02-27 09:41:33][trace] srs on_connect: client id=4, ip=192.168.1.179, vhost=__defaultVhost__, app=live, pageUrl=
127.0.0.1 - - [27/Feb/2014:09:41:33] <span class="pl-s"><span class="pl-pds">"</span>POST /api/v1/clients HTTP/1.1<span class="pl-pds">"</span></span> 200 1 <span class="pl-s"><span class="pl-pds">"</span><span class="pl-pds">"</span></span> <span class="pl-s"><span class="pl-pds">"</span>srs(simple rtmp server)0.9.2<span class="pl-pds">"</span></span></pre></div>

<p>播放SRS的流时，也会调用HTTP接口：</p>

<div class="highlight highlight-source-shell"><pre>[2014-02-27 09:41:50][trace] post to clients, req={<span class="pl-s"><span class="pl-pds">"</span>action<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>on_connect<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>client_id<span class="pl-pds">"</span></span>:5,<span class="pl-s"><span class="pl-pds">"</span>ip<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>192.168.1.179<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>vhost<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>__defaultVhost__<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>app<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>live<span class="pl-pds">"</span></span>,<span class="pl-s"><span class="pl-pds">"</span>pageUrl<span class="pl-pds">"</span></span>:<span class="pl-s"><span class="pl-pds">"</span>http://dev.chnvideo.com:3080/players/rtmp/<span class="pl-pds">"</span></span>}
[2014-02-27 09:41:50][trace] srs on_connect: client id=5, ip=192.168.1.179, vhost=__defaultVhost__, app=live, pageUrl=http://dev.chnvideo.com:3080/players/rtmp/
127.0.0.1 - - [27/Feb/2014:09:41:50] <span class="pl-s"><span class="pl-pds">"</span>POST /api/v1/clients HTTP/1.1<span class="pl-pds">"</span></span> 200 1 <span class="pl-s"><span class="pl-pds">"</span><span class="pl-pds">"</span></span> <span class="pl-s"><span class="pl-pds">"</span>srs(simple rtmp server)0.9.2<span class="pl-pds">"</span></span></pre></div>