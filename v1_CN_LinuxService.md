<h1><a id="user-content-srs系统服务" class="anchor" href="#srs%E7%B3%BB%E7%BB%9F%E6%9C%8D%E5%8A%A1" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS系统服务</h1>

<p>SRS提供多种启动的方式，包括：</p>

<ul>
<li>在git目录直接启动，简单直接，但系统重启后需要手动启动。</li>
<li>系统服务，init.d脚本：SRS提供<code>simple-rtmp-server/trunk/etc/init.d/srs</code>脚本，可以作为CentOS或者Ubuntu的系统服务自动启动。</li>
</ul>

<p>可以直接下载release的binary，提供了几个常见系统的安装包，安装程序会安装系统服务，直接以系统服务启动即可。参考：<a href="http://winlinvip.github.io/srs.release">Github: release</a>或者<a href="http://ossrs.net/">国内镜像: release</a></p>

<h2>
<a id="user-content-直接启动" class="anchor" href="#%E7%9B%B4%E6%8E%A5%E5%90%AF%E5%8A%A8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>直接启动</h2>

<p>若不需要添加到系统服务，每次重启后需要手动启动SRS，可以直接在srs的trunk目录执行脚本：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c1">cd</span> /home/winlin/_git/simple-rtmp-server/trunk <span class="pl-k">&amp;&amp;</span>
./etc/init.d/srs start</pre></div>

<h2>
<a id="user-content-linuxservice" class="anchor" href="#linuxservice" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>LinuxService</h2>

<p>SRS作为系统服务启动，需要以下几步：</p>

<ul>
<li>安装srs：安装脚本会自动修改init.d脚本，将<code>ROOT="./"</code>改为安装目录。</li>
<li>链接安装目录的<code>init.d/srs</code>到<code>/etc/init.d/srs</code>
</li>
<li>添加到系统服务，CentOS和Ubuntu方法不一样。</li>
</ul>

<p><strong>Step1:</strong> 安装SRS</p>

<p>编译SRS后，可执行命令安装SRS：</p>

<div class="highlight highlight-source-shell"><pre>make <span class="pl-k">&amp;&amp;</span> sudo make install</pre></div>

<p>安装命令会将srs默认安装到<code>/usr/local/srs</code>中，可以在configure时指定其他目录，譬如<code>./configure --prefix=`pwd`/_release</code>可以安装到当前目录的_release目录（可以不用sudo安装，直接用<code>make install</code>即可安装。</p>

<p><strong>Step2:</strong> 链接脚本：</p>

<div class="highlight highlight-source-shell"><pre>sudo ln -sf \
    /usr/local/srs/etc/init.d/srs \
    /etc/init.d/srs</pre></div>

<p>备注：若SRS安装到其他目录，将<code>/usr/local/srs</code>替换成其他目录。</p>

<p>备注：也可以使用其他的名称，譬如<code>/etc/init.d/srs</code>，可以任意名称，启动时也用该名称。</p>

<p><strong>Step3:</strong>添加服务：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c">#centos 6</span>
sudo /sbin/chkconfig --add srs</pre></div>

<p>或者</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c">#ubuntu12</span>
sudo update-rc.d srs defaults</pre></div>

<h2>
<a id="user-content-使用initd脚本管理srs" class="anchor" href="#%E4%BD%BF%E7%94%A8initd%E8%84%9A%E6%9C%AC%E7%AE%A1%E7%90%86srs" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>使用init.d脚本管理SRS</h2>

<p>查看SRS状态：</p>

<div class="highlight highlight-source-shell"><pre>/etc/init.d/srs status</pre></div>

<p>启动SRS：</p>

<div class="highlight highlight-source-shell"><pre>/etc/init.d/srs start</pre></div>

<p>停止SRS：</p>

<div class="highlight highlight-source-shell"><pre>/etc/init.d/srs stop</pre></div>

<p>重启SRS：</p>

<div class="highlight highlight-source-shell"><pre>/etc/init.d/srs restart</pre></div>

<p>Reload SRS：</p>

<div class="highlight highlight-source-shell"><pre>/etc/init.d/srs reload</pre></div>

<h2>
<a id="user-content-安装srs-api" class="anchor" href="#%E5%AE%89%E8%A3%85srs-api" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>安装SRS-API</h2>

<p>SRS支持安装SRS到<code>/usr/local/srs</code>目录，用户在configure时可以修改这个目录。</p>

<p>SRS的API即api-server，SRS可以调用api-server提供的http接口，需要打开<code>--with-http-callback</code>支持。SRS使用python(cherrypy)编写的server.py，直接运行脚本。</p>

<p>API服务器主要提供http调用服务，提供demo运行的页面，播放器和编码器视频会议等DEMO。也就是说，启动api之后，可以访问<code>http://192.168.1.170:8085</code>即可以看到DEMO的页面，播放器/编码器/视频会议都可以使用，不过有些DEMO的功能不支持（譬如测速，演示流等，参考<a href="v1_CN_SampleDemo">Usage: Demo</a>）。</p>

<p><strong>Step1:</strong> 配置时打开demo支持：</p>

<div class="highlight highlight-source-shell"><pre>./configure --with-hls --with-ffmpeg --with-http-callback --with-ffmpeg</pre></div>

<p><strong>Step2:</strong> 安装api：</p>

<div class="highlight highlight-source-shell"><pre>make <span class="pl-k">&amp;&amp;</span> sudo make install-api</pre></div>

<p>安装后，可以启动api：</p>

<div class="highlight highlight-source-shell"><pre>/usr/local/srs/etc/init.d/srs-api start</pre></div>

<p>即可以观看demo的页面。推流需要自己手动推流。若需要观看所有演示，直接用脚本启动，参考：<a href="v1_CN_SampleDemo">Usage: Demo</a></p>

<p>注意：安装srs-api适用于使用播放器的客户，使用推流编码器的客户，以及使用视频会议demo的客户。总之只会启动api-server，所以默认那些演示流是不会起来的。</p>

<p>注意：也可以直接在srs的git目录启动<code>./etc/init.d/simple-rtmp-servr-api start</code>，不必安装。</p>

<p>注意：也可以以系统服务方式启动api-server，参考前面srs以系统服务方式启动的例子。</p>

<p><strong>Step3:</strong> 软链api脚本：</p>

<div class="highlight highlight-source-shell"><pre>sudo ln -sf \
    /usr/local/srs/etc/init.d/srs-api \
    /etc/init.d/srs-api</pre></div>

<p><strong>Step4:</strong> 加入服务：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c">#centos 6</span>
sudo /sbin/chkconfig --add srs-api</pre></div>

<p>或者</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c">#ubuntu12</span>
sudo update-rc.d srs-api defaults</pre></div>

<p><strong>Step5:</strong> 管理SRS-api服务：</p>

<p>查看SRS-api状态：</p>

<div class="highlight highlight-source-shell"><pre>/etc/init.d/srs-api status</pre></div>

<p>启动SRS-api：</p>

<div class="highlight highlight-source-shell"><pre>/etc/init.d/srs-api start</pre></div>

<p>停止SRS-api：</p>

<div class="highlight highlight-source-shell"><pre>/etc/init.d/srs-api stop</pre></div>

<p>重启SRS-api：</p>

<div class="highlight highlight-source-shell"><pre>/etc/init.d/srs-api restart</pre></div>