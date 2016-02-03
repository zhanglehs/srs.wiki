<h1><a id="user-content-drm" class="anchor" href="#drm" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>DRM</h1>

<p>DRM重要的功能就是防盗链，只有允许的用户，才能访问服务器的流。有多种DRM的方式：</p>

<ul>
<li>refer防盗链：检查用户从哪个网站过来的。譬如不是从公司的页面过来的人都不让看。</li>
<li>token防盗链：用户在播放时，必须先申请token，SRS会回调http检查这个token合法性。</li>
<li>FMS token tranverse：边缘RTMP服务器收到每个连接，都去上行节点验证，即token穿越认证。</li>
<li>Access服务器：专门的access服务器负责DRM。譬如adobe的access服务器。</li>
<li>推流认证：adobe的RTMP推流时，支持几种认证方式，这个也可以归于防盗链概念。</li>
</ul>

<h2>
<a id="user-content-refer-authentication" class="anchor" href="#refer-authentication" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Refer Authentication</h2>

<p>SRS支持refer防盗链，adobe的flash在播放RTMP流时，会把页面的http url放在请求中，
as客户端代码不可以更改。当然如果用自己的客户端，不用flash播放流，就可以随意伪造了；
尽管如此，refer防盗链还是能防住相当一部分盗链。</p>

<p>配置Refer防盗链，在vhost中开启refer即可，可以指定publish和play的refer：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># the vhost for antisuck.</span>
vhost refer.anti_suck.com {
    <span class="pl-c"># the common refer for play and publish.</span>
    <span class="pl-c"># if the page url of client not in the refer, access denied.</span>
    <span class="pl-c"># if not specified this field, allow all.</span>
    <span class="pl-c"># default: not specified.</span>
    refer           github.com github.io<span class="pl-k">;</span>
    <span class="pl-c"># refer for publish clients specified.</span>
    <span class="pl-c"># the common refer is not overrided by this.</span>
    <span class="pl-c"># if not specified this field, allow all.</span>
    <span class="pl-c"># default: not specified.</span>
    refer_publish   github.com github.io<span class="pl-k">;</span>
    <span class="pl-c"># refer for play clients specified.</span>
    <span class="pl-c"># the common refer is not overrided by this.</span>
    <span class="pl-c"># if not specified this field, allow all.</span>
    <span class="pl-c"># default: not specified.</span>
    refer_play      github.com github.io<span class="pl-k">;</span>
}</pre></div>

<h2>
<a id="user-content-token-authentication" class="anchor" href="#token-authentication" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Token Authentication</h2>

<p>token类似于refer，不过是放在RTMP url中，或者在connect的请求参数中：</p>

<ul>
<li>token在RTMP url，譬如：<code>rtmp://vhost/app?token=xxxx/stream</code>，这样服务器在on_connect回调接口中，
就会把url带过去验证。参考：<a href="v1_CN_HTTPCallback">HTTP callback</a>
</li>
<li>token在connect的参数中：as函数NetConnection.connect(url, token)，服务器也可以拿到这个token。注意：SRS目前不支持。</li>
</ul>

<p>token比refer更强悍，可以指定超时时间，可以变更token之类。可惜就是需要服务器端做定制，做验证。
SRS提供http回调来做验证，已经有人用这种方式做了，比较简单靠谱。</p>

<p>举个常用的token认证的例子：</p>

<ol>
<li>用户在web页面登录，服务器可以生成一个token，譬如token=md5(time+id+私钥+有效期)=88195f8943e5c944066725df2b1706f8</li>
<li>服务器返回给用户一个地址，带token，譬如：rtmp://192.168.1.10/live?time=1402307089&amp;expire=3600&amp;token=88195f8943e5c944066725df2b1706f8/livestream</li>
<li>配置srs的http回调，<code>on_connect http://127.0.0.1:8085/api/v1/clients;</code>，
参考：<a href="v1_CN_HTTPCallback#config-srs">HTTP callback</a>
</li>
<li>用户播放时，srs会回调那个地址，解析请求的内容，里面的tcUrl就有那些认证信息。
按同样的算法验证，如果md5变了就返回错误，srs就会拒绝连接。如果返回0就会接受连接。</li>
</ol>

<h2>
<a id="user-content-tokentraverse" class="anchor" href="#tokentraverse" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>TokenTraverse</h2>

<p>Token防盗链的穿越，指的是在origin-edge集群中，客户播放edge边缘服务器的流时，
边缘将认证的token发送给源站进行验证，即token穿越。</p>

<p>FMS的edge和FMS的origin使用私有协议，使用一个连接回源取数据，一个连接回源传输控制命令，
譬如token穿越就是在这个连接做的。参考：<a href="https://github.com/simple-rtmp-server/srs/issues/104">https://github.com/simple-rtmp-server/srs/issues/104</a></p>

<p>token认证建议使用http方式，也就是说客户端连接到边缘时，边缘使用http回调方式验证token。
像fms那种token穿越，是需要走RTMP协议，其他开源服务器一般都不支持这种方式（中国特色）。</p>

<p>SRS可以支持类似fms的token穿越，不过实现方式稍微有区别，不是采用fms edge的私有协议，
而是每次新开一个连接回源验证，验证通过后边缘才提供服务。也就是边缘先做一个完全的代理。</p>

<p>SRS这种方式的特点是：</p>

<ul>
<li>在token认证上，能和fms源站对接，fms源站感觉不到什么区别。</li>
<li>每次边缘都会新开连接去验证，开销会大一些；而且只限于connect事件验证，马上验证过后就会收到disconnect事件。</li>
<li>会导致源站的短连接过多（连接验证token，断开），不过可以加一层fms edge解决，这样比所有都是fms edge要好。</li>
</ul>

<p>对于源站短连接过多的问题，可以加一层fms边缘缓解，假设1000个客户端连接到边缘：</p>

<ul>
<li>srs =&gt; 客户fms 这种方案，会有1000个连接去回源验证，然后断开。</li>
<li>srs =&gt; cdn-fms =&gt; 客户fms 这种方案，会有1000个连接去cdn的fms去验证，只有1个连接去客户那边验证。</li>
</ul>

<p>SRS的token穿越(traverse)的配置，参考<code>edge.token.traverse.conf</code>：</p>

<div class="highlight highlight-source-shell"><pre>listen              1935<span class="pl-k">;</span>
vhost __defaultVhost__ {
    mode            remote<span class="pl-k">;</span>
    origin          127.0.0.1:19350<span class="pl-k">;</span>
    token_traverse  on<span class="pl-k">;</span>
}</pre></div>

<h2>
<a id="user-content-access服务器" class="anchor" href="#access%E6%9C%8D%E5%8A%A1%E5%99%A8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Access服务器</h2>

<p>SRS暂时不支持。</p>

<h2>
<a id="user-content-推流认证" class="anchor" href="#%E6%8E%A8%E6%B5%81%E8%AE%A4%E8%AF%81" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>推流认证</h2>

<p>SRS暂时不支持，是RTMP特殊的握手协议。</p>