<h1><a id="user-content-http-api" class="anchor" href="#http-api" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>HTTP API</h1>

<p>SRS提供HTTP接口，供外部程序管理服务器，并支持跨域（js可以直接控制和获取服务器的各种信息）。</p>

<p>下面是ossrs.net一台演示SRS的二维码，使用微信扫描即可看到这台服务器的版本：</p>

<p><img src="https://camo.githubusercontent.com/f0ea24329ee2f03ba758b8b597c49d1dc777eee6/687474703a2f2f77696e6c696e7669702e6769746875622e696f2f7372732e72656c656173652f77696b692f696d616765732f64656d6f2e6170692e706e673f7631" alt="SRS" data-canonical-src="http://winlinvip.github.io/srs.release/wiki/images/demo.api.png?v1"></p>

<h2>
<a id="user-content-设计原则" class="anchor" href="#%E8%AE%BE%E8%AE%A1%E5%8E%9F%E5%88%99" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>设计原则</h2>

<p>SRS的HTTP接口遵循最简单原则，主要包括：</p>

<ul>
<li>只提供json数据格式接口，要求请求和响应的数据全都是json。</li>
<li>不提供html数据，譬如运行SRS后，浏览器打开HTTP接口或HTTP服务地址，看到的是json，不是html。</li>
<li>发生错误时，支持HTTP错误码，或者json中的code错误码。</li>
</ul>

<h2>
<a id="user-content-build" class="anchor" href="#build" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Build</h2>

<p>SRS需要打开HTTPApi选项，参考：<a href="v2_CN_Build">configure选项</a></p>

<div class="highlight highlight-source-shell"><pre>./configure --with-http-api <span class="pl-k">&amp;&amp;</span> make</pre></div>

<h2>
<a id="user-content-config" class="anchor" href="#config" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Config</h2>

<p>配置文件需要开启http-api：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
<span class="pl-c"># system statistics section.</span>
<span class="pl-c"># the main cycle will retrieve the system stat,</span>
<span class="pl-c"># for example, the cpu/mem/network/disk-io data,</span>
<span class="pl-c"># the http api, for instance, /api/v1/summaries will show these data.</span>
<span class="pl-c"># @remark the heartbeat depends on the network,</span>
<span class="pl-c">#       for example, the eth0 maybe the device which index is 0.</span>
stats {
    <span class="pl-c"># the index of device ip.</span>
    <span class="pl-c"># we may retrieve more than one network device.</span>
    <span class="pl-c"># default: 0</span>
    network         0<span class="pl-k">;</span>
    <span class="pl-c"># the device name to stat the disk iops.</span>
    <span class="pl-c"># ignore the device of /proc/diskstats if not configed.</span>
    disk            sda sdb xvda xvdb<span class="pl-k">;</span>
}
<span class="pl-c"># api of srs.</span>
<span class="pl-c"># the http api config, export for external program to manage srs.</span>
<span class="pl-c"># user can access http api of srs in browser directly, for instance, to access by:</span>
<span class="pl-c">#       curl http://192.168.1.170:1985/api/v1/reload</span>
<span class="pl-c"># which will reload srs, like cmd killall -1 srs, but the js can also invoke the http api,</span>
<span class="pl-c"># where the cli can only be used in shell/terminate.</span>
http_api {
    <span class="pl-c"># whether http api is enabled.</span>
    <span class="pl-c"># default: off</span>
    enabled         on<span class="pl-k">;</span>
    <span class="pl-c"># the http api listen entry is &lt;[ip:]port&gt;</span>
    <span class="pl-c"># for example, 192.168.1.100:1985</span>
    <span class="pl-c"># where the ip is optional, default to 0.0.0.0, that is 1985 equals to 0.0.0.0:1985</span>
    <span class="pl-c"># default: 1985</span>
    listen          1985<span class="pl-k">;</span>
    <span class="pl-c"># whether enable crossdomain request.</span>
    <span class="pl-c"># default: on</span>
    crossdomain     on<span class="pl-k">;</span>
}
vhost __defaultVhost__ {
}</pre></div>

<p>其中，<code>http_api</code>开启了HTTP API，<code>stats</code>配置了SRS后台统计的信息，包括：</p>

<ul>
<li>network: 这个配置了heartbeat使用的网卡ip，即SRS主动汇报的网卡信息。参考<a href="https://github.com/simple-rtmp-server/srs/wiki/v1_CN_Heartbeat">Heartbeat</a>
</li>
<li>disk: 这个配置了需要统计的磁盘的IOPS，可以通过<code>cat /proc/diskstats</code>命令获得名称，譬如阿里云的磁盘名称叫xvda.</li>
</ul>

<h2>
<a id="user-content-start" class="anchor" href="#start" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Start</h2>

<p>启动服务器：<code>./objs/srs -c http-api.conf</code></p>

<p>访问api：浏览器打开地址<a href="http://192.168.1.170:1985/api/v1">http://192.168.1.170:1985/api/v1</a></p>

<p>请注意：请将<code>192.168.1.170</code>或者下面提到的任何服务器IP，换成您的服务器的IP。</p>

<h2>
<a id="user-content-性能" class="anchor" href="#%E6%80%A7%E8%83%BD" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>性能</h2>

<p>机器：虚拟机CentOS6-64位，4CPU，T430笔记本，VirtualBox</p>

<p>10%CPU，10000次请求，27秒，平均370次请求/秒，30毫秒一个请求</p>

<div class="highlight highlight-source-shell"><pre>top - 09:59:49 up 3 days, 50 min,  4 users,  load average: 0.00, 0.00, 0.00
Tasks: 140 total,   1 running, 139 sleeping,   0 stopped,   0 zombie
Cpu(s): 11.6%us, 20.0%sy,  0.0%ni, 66.7%id,  0.0%wa,  0.0%hi,  1.8%si,  0.0%st
Mem:   2055440k total,   990148k used,  1065292k free,   228544k buffers
Swap:  2064376k total,        0k used,  2064376k free,   486620k cached
  PID USER      PR  NI  VIRT  RES  SHR S %CPU %MEM    TIME+  COMMAND
29696 winlin    20   0 15872 1592 1360 S  9.3  0.1   0:14.21 ./objs/srs -c console.conf</pre></div>

<div class="highlight highlight-source-shell"><pre>[winlin@dev6 srs]$ <span class="pl-k">time</span> <span class="pl-k">for</span><span class="pl-s"><span class="pl-pds">((</span>i<span class="pl-k">=</span><span class="pl-c1">0</span>;i<span class="pl-k">&lt;</span><span class="pl-c1">10000</span>;i<span class="pl-k">++</span><span class="pl-pds">))</span></span><span class="pl-k">;</span> <span class="pl-k">do</span> curl http://127.0.0.1:1985/api <span class="pl-k">&gt;</span>/dev/null <span class="pl-k">2&gt;&amp;1</span><span class="pl-k">;</span> <span class="pl-k">done</span>

real    0m27.375s
user    0m8.223s
sys 0m16.289s</pre></div>

<h2>
<a id="user-content-访问api" class="anchor" href="#%E8%AE%BF%E9%97%AEapi" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>访问api</h2>

<p>直接在浏览器中就可以访问，或者用curl发起http请求。</p>

<p>SRS提供了api的面包屑，可以从根目录开始导航，不需要任何记忆。一般的字段包括：</p>

<ul>
<li>code表示错误码，按照linux惯例，0表示成功。</li>
<li>urls表示是面包屑导航，该api下面的子api（链接）。</li>
<li>data表示最后一级提供服务的api，返回的数据。</li>
</ul>

<p>另外，提供服务的api按照HTTP RESTful规则是复数，譬如versions/authors，表示资源。HTTP的各种方法表示操作，譬如GET查询，PUT更新，DELETE删除。参考：<a href="http://www.redmine.org/projects/redmine/wiki/Rest_api">Redmine HTTP Rest api</a></p>

<p>根目录：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># curl http://192.168.1.170:1985/</span>
    <span class="pl-s"><span class="pl-pds">"</span>urls<span class="pl-pds">"</span></span>: {
        <span class="pl-s"><span class="pl-pds">"</span>api<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>the api root<span class="pl-pds">"</span></span>
    }</pre></div>

<p>返回的urls表示子链接可以访问。接着访问：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># curl http://192.168.1.170:1985/api/</span>
    <span class="pl-s"><span class="pl-pds">"</span>urls<span class="pl-pds">"</span></span>: {
        <span class="pl-s"><span class="pl-pds">"</span>v1<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>the api version 1.0<span class="pl-pds">"</span></span>
    }</pre></div>

<p>继续：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># curl http://192.168.1.170:1985/api/v1/</span>
    <span class="pl-s"><span class="pl-pds">"</span>urls<span class="pl-pds">"</span></span>: {
        <span class="pl-s"><span class="pl-pds">"</span>versions<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>the version of SRS<span class="pl-pds">"</span></span>,
        <span class="pl-s"><span class="pl-pds">"</span>authors<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>the primary authors and contributors<span class="pl-pds">"</span></span>
    }</pre></div>

<p>继续：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># curl http://192.168.1.170:1985/api/v1/versions</span>
        <span class="pl-s"><span class="pl-pds">"</span>major<span class="pl-pds">"</span></span>: 0,
        <span class="pl-s"><span class="pl-pds">"</span>minor<span class="pl-pds">"</span></span>: 9,
        <span class="pl-s"><span class="pl-pds">"</span>revision<span class="pl-pds">"</span></span>: 43,
        <span class="pl-s"><span class="pl-pds">"</span>version<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>0.9.43<span class="pl-pds">"</span></span></pre></div>

<p>或者：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># curl http://192.168.1.170:1985/api/v1/authors</span>
        <span class="pl-s"><span class="pl-pds">"</span>primary_authors<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>winlin,wenjie.zhao<span class="pl-pds">"</span></span>,
        <span class="pl-s"><span class="pl-pds">"</span>contributors_link<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>https://github.com/simple-rtmp-server/srs/blob/master/AUTHORS.txt<span class="pl-pds">"</span></span>,
        <span class="pl-s"><span class="pl-pds">"</span>contributors<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>winlin&lt;winlin@vip.126.com&gt; wenjie.zhao&lt;740936897@qq.com&gt; xiangcheng.liu&lt;liuxc0116@foxmail.com&gt; naijia.liu&lt;youngcow@youngcow.net&gt; alcoholyi&lt;alcoholyi@qq.com&gt; <span class="pl-pds">"</span></span></pre></div>

<p>SRS的API属于“自解释型，HTTP RESTful API”</p>

<h2>
<a id="user-content-error-code" class="anchor" href="#error-code" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Error Code</h2>

<p>SRS可能返回HTTP错误，即Status不等于200；或者在HTTP Status为200时，响应的json的code不为0.</p>

<p>譬如，返回HTTP错误：</p>

<pre><code>winlin:~ winlin$ curl -v http://127.0.0.1:1985 &amp;&amp; echo ""
&lt; HTTP/1.1 404 Not Found
&lt; Connection: Keep-Alive
&lt; Content-Length: 9
&lt; Content-Type: text/plain; charset=utf-8
&lt; Server: SRS/2.0.184
&lt; 
Not Found
</code></pre>

<p>譬如，HTTP200时内容中code不等于0：</p>

<pre><code>winlin:~ winlin$ curl -v http://127.0.0.1:1985/api/v1/tests/errors &amp;&amp; echo ""
&lt; HTTP/1.1 200 OK
&lt; Connection: Keep-Alive
&lt; Content-Length: 12
&lt; Content-Type: application/json
&lt; Server: SRS/2.0.184
&lt; 
{"code":100}
</code></pre>

<p>用户应该处理这两种错误。</p>

<h2>
<a id="user-content-crossdomain" class="anchor" href="#crossdomain" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Crossdomain</h2>

<p>SRS HTTP API支持跨域，js可以直接调用srs的http api。</p>

<p>SRS支持两种跨域方式：</p>

<ul>
<li>OPTIONS: jquery可以直接跨域请求API，浏览器会发送一个OPTIONS跨域请求，SRS允许跨域后，浏览器再次发起API请求。</li>
<li>JSONP: jquery/angularjs可以发起JSONP跨域请求，服务器会将响应作为js文件，内容是调用一个函数，函数名由QueryString中的callback指定。</li>
<li>JSONP-DELETE: JSONP只能GET，因此DELETE方法是由QueryString的method指定的。</li>
</ul>

<p>JSONP实例，例如：</p>

<pre><code>GET http://localhost:1985/api/v1/vhosts/?callback=JSON_CALLBACK
JSON_CALLBACK({"code":0,"server":13449})
GET http://localhost:1985/api/v1/vhosts/100?callback=JSON_CALLBACK&amp;method=DELETE
JSON_CALLBACK({"code":0})
</code></pre>

<h2>
<a id="user-content-server-id" class="anchor" href="#server-id" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Server ID</h2>

<p>SRS返回的api中都会带有<code>server</code>的信息，即Server的ID，用来标识服务器。客户端在获取信息时，必须检查ServerID是否改变，改变时就是服务器重启，之前所有的数据都应该作废了。</p>

<h2>
<a id="user-content-api-nevigation" class="anchor" href="#api-nevigation" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>API Nevigation</h2>

<p>SRS提供了API的导航，即所有支持的API及描述。</p>

<p>地址是：<code>http://192.168.1.170:1985/api/v1</code>，主要包含的子api有：</p>

<table>
<thead>
<tr>
<th>API</th>
<th>Example</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>server</td>
<td>4481</td>
<td>服务器标识</td>
</tr>
<tr>
<td>versions</td>
<td>/api/v1/versions</td>
<td>获取服务器版本信息</td>
</tr>
<tr>
<td>summaries</td>
<td>/api/v1/summaries</td>
<td>获取服务器的摘要信息</td>
</tr>
<tr>
<td>rusages</td>
<td>/api/v1/rusages</td>
<td>获取服务器资源使用信息</td>
</tr>
<tr>
<td>self_proc_stats</td>
<td>/api/v1/self_proc_stats</td>
<td>获取服务器进程信息</td>
</tr>
<tr>
<td>system_proc_stats</td>
<td>/api/v1/system_proc_stats</td>
<td>获取服务器所有进程情况</td>
</tr>
<tr>
<td>meminfos</td>
<td>/api/v1/meminfos</td>
<td>获取服务器内存使用情况</td>
</tr>
<tr>
<td>authors</td>
<td>/api/v1/authors</td>
<td>获取作者、版权和License信息</td>
</tr>
<tr>
<td>features</td>
<td>/api/v1/features</td>
<td>获取系统支持的功能列表</td>
</tr>
<tr>
<td>requests</td>
<td>/api/v1/requests</td>
<td>获取请求的信息，即当前发起的请求的详细信息</td>
</tr>
<tr>
<td>vhosts</td>
<td>/api/v1/vhosts</td>
<td>获取服务器上的vhosts信息</td>
</tr>
<tr>
<td>streams</td>
<td>/api/v1/streams</td>
<td>获取服务器的streams信息</td>
</tr>
<tr>
<td>clients</td>
<td>/api/v1/clients</td>
<td>获取服务器的clients信息，默认获取前10个</td>
</tr>
</tbody>
</table>

<h2>
<a id="user-content-summaries" class="anchor" href="#summaries" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Summaries</h2>

<p>SRS提供系统的摘要信息接口，譬如当前的内存、CPU、网络、负载使用率。</p>

<p>地址为：<code>http://192.168.1.170:1985/api/v1/summaries</code></p>

<h2>
<a id="user-content-vhosts" class="anchor" href="#vhosts" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Vhosts</h2>

<p>SRS提供获取所有vhost的接口，vhost中的server为srs的id，用来标识是否服务器重启了。</p>

<p>地址为：<code>http://192.168.1.170:1985/api/v1/vhosts</code></p>

<p>还可以继续处理某个vhost的信息，譬如<code>http://192.168.1.170:1985/api/v1/vhosts/3756</code></p>

<h2>
<a id="user-content-streams" class="anchor" href="#streams" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Streams</h2>

<p>SRS提供获取所有stream的接口，stream中的server为srs的id，用来标识是否服务器重启了。vhost为stream所属的vhost的id。</p>

<p>地址为：<code>http://192.168.1.170:1985/api/v1/streams</code></p>

<p>还可以继续处理某个stream的信息，譬如<code>http://192.168.1.170:1985/api/v1/streams/3756</code></p>

<h2>
<a id="user-content-clients" class="anchor" href="#clients" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Clients</h2>

<p>SRS提供查询客户端信息的接口，和Vhosts或Streams不一样的是，Clients查询时需要指定start和count(默认start为0，count为10，即查询头10个clients)。</p>

<p>地址为：<code>http://192.168.1.170:1985/api/v1/clients</code></p>

<p>还可以继续处理某个client的信息，譬如<code>http://192.168.1.170:1985/api/v1/clients/3756</code></p>

<h2>
<a id="user-content-kickoff-client" class="anchor" href="#kickoff-client" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Kickoff Client</h2>

<p>可以踢掉连接的用户，SRS提供了HTTP RESTful接口：</p>

<pre><code>DELETE /api/v1/clients/{id}
</code></pre>

<p>可以先查询到需要踢掉的Client的ID：</p>

<pre><code>GET /api/v1/clients
</code></pre>

<p>若需要踢掉推流的Client，可以从streams接口中查询推流client的id：</p>

<pre><code>GET /api/v1/streams
or GET /api/v1/streams/6745
</code></pre>

<p>流信息中的<code>stream.publish.cid</code>就是推流的客户端id：</p>

<pre><code>1. GET http://192.168.1.170:1985/api/v1/streams/6745
2. Response stream.publish.cid:
stream: {
    publish: {
        active: true,
        cid: 107
    }
}
3. DELETE http://192.168.1.170:1985/api/v1/clients/107
</code></pre>

<p>备注：HTTP请求可以使用<a href="http://ossrs.net/srs.release/http-rest/index.html">HTTP REST Tool</a></p>

<p>备注：HTTP请求还可以使用Linux的工具<code>curl</code>，常见的请求如下：</p>

<pre><code>curl -v -X GET http://192.168.1.170:1985/api/v1/clients/426 &amp;&amp; echo ""
curl -v -X DELETE http://192.168.1.170:1985/api/v1/clients/426 &amp;&amp; echo ""
</code></pre>