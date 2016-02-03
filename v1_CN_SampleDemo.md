<a id="user-content-demo的部署" class="anchor" href="#demo%E7%9A%84%E9%83%A8%E7%BD%B2" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Demo的部署</h1>

<p>SRS的DEMO的部署，提供网页演示播放/推送RTMP到SRS，播放HLS，转码，视频会议等。</p>

<p><strong>注意：强烈建议初学者不要动demo，只要看demo就好；建议学完[Usage][Usage]的每个单独的使用，然后再动demo。</strong></p>

<p><strong>假设服务器的IP是：192.168.1.170</strong></p>

<p><strong>第一步，设置客户端hosts，注意是客户端（需要将demo.srs.com这个域名/vhost解析到服务器）</strong></p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># edit the folowing file:</span>
<span class="pl-c"># linux: /etc/hosts</span>
<span class="pl-c"># windows: C:\Windows\System32\drivers\etc\hosts</span>
<span class="pl-c"># where server ip is 192.168.1.170</span>
192.168.1.170 demo.srs.com</pre></div>

<p><strong>第二步，获取SRS。</strong>详细参考<a href="v1_CN_Git">GIT获取代码</a></p>

<div class="highlight highlight-source-shell"><pre>git clone https://github.com/simple-rtmp-server/srs
<span class="pl-c1">cd</span> simple-rtmp-server/trunk</pre></div>

<p>或者使用git更新已有代码：</p>

<div class="highlight highlight-source-shell"><pre>git pull</pre></div>

<p><strong>第三步，编译SRS。</strong>详细参考<a href="v2_CN_Build">Build</a></p>

<div class="highlight highlight-source-shell"><pre>bash scripts/build.sh</pre></div>

<p><strong>第三步，启动SRS的DEMO，启动ffmpeg/api-server/srs等。</strong></p>

<div class="highlight highlight-source-shell"><pre>bash scripts/run.sh</pre></div>

<p>访问SRS的DEMO：<a href="http://demo.srs.com:8085">http://demo.srs.com:8085</a></p>

<p><strong>第四步，停止SRS的DEMO，停止ffmpeg/api-server/srs等。</strong></p>

<div class="highlight highlight-source-shell"><pre>bash scripts/stop.sh</pre></div>

<p>备注：DEMO的所有链接都是可以点的，所有功能都是可用的。</p>

<p>备注：请将所有实例的IP地址192.168.1.170都换成部署的服务器IP地址。</p>

<p>备注：DEMO不依赖nginx，使用cherrypy做演示网站以及分发HLS，依赖FFMPEG需要演示转码。</p>