<h1><a id="user-content-编译srs" class="anchor" href="#%E7%BC%96%E8%AF%91srs" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>编译SRS</h1>

<p>本文说明了如何编译和打包SRS，另外，可以直接下载release的binary，提供了几个常见系统的安装包，安装程序会安装系统服务，直接以系统服务启动即可。参考：<a href="http://winlinvip.github.io/srs.release/releases/">Github: release</a>或者<a href="http://www.ossrs.net/srs.release/releases/">国内镜像: release</a></p>

<h2>
<a id="user-content-操作系统" class="anchor" href="#%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>操作系统</h2>

<ul>
<li>README中的Usage，在<strong>Centos6.x/Ubuntu12</strong>下面测试成功。按照Step操作后，浏览器中打开服务器地址就能观看所有的DEMO。</li>
<li>DEMO演示了所有SRS的功能，特别是ffmpeg依赖的库巨多，因此为了简化，推荐使用<strong>Centos6.x/Ubuntu12</strong>.</li>
<li>若的确需要在其他系统下编译SRS，下面说明SRS依赖的各种库，可以关掉某些功能减少编译的依赖。</li>
</ul>

<h2>
<a id="user-content-关闭防火墙和selinux" class="anchor" href="#%E5%85%B3%E9%97%AD%E9%98%B2%E7%81%AB%E5%A2%99%E5%92%8Cselinux" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>关闭防火墙和selinux</h2>

<p>有时候启动没有问题，但是就是看不了，原因是防火墙和selinux开着。</p>

<p>可以用下面的方法关掉防火墙：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># disable the firewall</span>
sudo /etc/init.d/iptables stop
sudo /sbin/chkconfig iptables off</pre></div>

<p>selinux也需要disable，运行命令<code>getenforce</code>，若不是Disabled，执行下面的步骤：</p>

<ol>
<li>编辑配置文件：<code>sudo vi /etc/sysconfig/selinux</code>
</li>
<li>把SELINUX的值改为disabled：<code>SELINUX=disabled</code>
</li>
<li>重启系统：<code>sudo init 6</code>
</li>
</ol>

<h2>
<a id="user-content-编译和启动" class="anchor" href="#%E7%BC%96%E8%AF%91%E5%92%8C%E5%90%AF%E5%8A%A8" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>编译和启动</h2>

<p>确定用什么编译选项后（参考下面的说明），编译SRS其实很简单。只需要RTMP和HLS：</p>

<pre><code>./configure &amp;&amp; make
</code></pre>

<p>指定配置文件，即可启动SRS：</p>

<div class="highlight highlight-source-shell"><pre>./objs/srs -c conf/srs.conf</pre></div>

<p>推RTMP流和观看，参考<a href="v1_CN_SampleRTMP">Usage: RTMP</a></p>

<p>更多使用方法，参考<a href="https://github.com/simple-rtmp-server/srs/tree/1.0release#usage">Usage</a></p>

<h2>
<a id="user-content-编译选项和预设集" class="anchor" href="#%E7%BC%96%E8%AF%91%E9%80%89%E9%A1%B9%E5%92%8C%E9%A2%84%E8%AE%BE%E9%9B%86" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>编译选项和预设集</h2>

<p>SRS提供了详细的编译选项来控制功能的开关，以及提供了一些有用的预设，针对不同的应用场景默认选项。</p>

<p>SRS会先应用预设集，然后应用用户的选项，譬如：<code>./configure --rtmp-hls --with-http-api</code>，应用顺序为：</p>

<ul>
<li>首先应用预设集：--rtmp-hls，开启ssl/hls，其他功能都处于关闭状态。</li>
<li>应用用户选项：--with-http-api，开启http api接口。</li>
</ul>

<p>所以这个编译命令最后支持的功能是：RTMP+HLS+HTTP接口</p>

<p>支持的预设集参考末尾的参数列表，或者执行：<code>./configure -h</code>查看。</p>

<h2>
<a id="user-content-jobs加速编译" class="anchor" href="#jobs%E5%8A%A0%E9%80%9F%E7%BC%96%E8%AF%91" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>jobs:加速编译</h2>

<p>由于SRS在configure时需要编译ffmpeg/nginx，这个过程会很漫长，如果你有多核机器，那么可以使用jobs来并行编译。</p>

<ul>
<li>configure: 在编译srs依赖的工具时可以并行编译。</li>
<li>make: 在编译srs时可以使用并行编译。</li>
</ul>

<p>srs并行编译和串行编译的项目包括（srs会自动判断，不需要用户指定）：</p>

<ul>
<li>srs: 支持并行编译。</li>
<li>st-1.9: 串行编译，库比较小，编译时间很短。</li>
<li>http-parser: 串行编译，库比较小，编译时间很短。</li>
<li>openssl: 串行编译，并行编译有问题。</li>
<li>nginx: 支持并行编译。</li>
<li>ffmpeg: 支持并行编译。</li>
<li>lame: 支持并行编译。ffmpeg用到的mp3库。</li>
<li>libaacplus: 串行编译，并行编译有问题。ffmpeg用到的aac库。</li>
<li>x264: 支持并行编译。ffmpeg用到的x264库。</li>
</ul>

<p>configure使用并行编译的方法如下：</p>

<div class="highlight highlight-source-shell"><pre>./configure --jobs=16</pre></div>

<p>注意：configure不支持make那样的"-jN"，只支持"--jobs[=N]"。</p>

<p>make使用并行编译的方法如下：</p>

<div class="highlight highlight-source-shell"><pre>// or make --jobs=16
make -j16</pre></div>

<h2>
<a id="user-content-package" class="anchor" href="#package" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>Package</h2>

<p>SRS提供了打包脚本，可以将srs打包（不包含nginx/ffmpeg等外部程序）。安装包也提供下载，参考本文开头部分。</p>

<p>打包脚本会编译srs，然后将srs的文件打包为zip（zip比tar通用）。详细参考package的帮助：</p>

<div class="highlight highlight-source-shell"><pre>[winlin@dev6 srs]$ ./scripts/package.sh --help

  --help                   print this message

  --x86-x64                configure with x86-x64 and make srs. 
  --arm                    configure with arm and make srs.</pre></div>

<h2>
<a id="user-content-srs依赖关系" class="anchor" href="#srs%E4%BE%9D%E8%B5%96%E5%85%B3%E7%B3%BB" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>SRS依赖关系</h2>

<p>SRS依赖于g++/gcc/make，st-1.9，http-parser2.1，ffmpeg，cherrypy，nginx，openssl-devel，python2。</p>

<p>除了g++/gcc/make基础工具，st-1.9是必选，其他都可以通过编译选项禁用。</p>

<h2>
<a id="user-content-自定义编译参数" class="anchor" href="#%E8%87%AA%E5%AE%9A%E4%B9%89%E7%BC%96%E8%AF%91%E5%8F%82%E6%95%B0" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>自定义编译参数</h2>

<p>SRS可以自定义编译器，譬如arm编译时使用arm-linux-g++而非g++。参考<a href="v1_CN_SrsLinuxArm#%E6%89%8B%E5%8A%A8%E7%BC%96%E8%AF%91srs">ARM：手动编译</a></p>

<p>注意：SRS和ST都可以通过编译前设置变量编译，但是ssl需要手动修改Makefile。还好ssl不用每次都编译。</p>

<h2>
<a id="user-content-编译的生成项目" class="anchor" href="#%E7%BC%96%E8%AF%91%E7%9A%84%E7%94%9F%E6%88%90%E9%A1%B9%E7%9B%AE" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>编译的生成项目</h2>

<p>configure和make将会生成一些项目，都在objs目录，其他会自动软链到objs目录。</p>

<ul>
<li>./objs/srs 启动SRS服务器</li>
<li>./objs/research/librtmp/srs_bandwidth_check linux测速工具</li>
<li>./objs/research/librtmp/srs_ingest_flv 将FLV文件采集为RTMP流工具</li>
<li>./objs/research/librtmp/srs_ingest_rtmp 将RTMP流采集为RTMP流工具</li>
<li>./objs/nginx/sbin/nginx 分发HLS用到的nginx服务器</li>
<li>research/api-server/server.py 启动HTTP hooks和DEMO视频会议用到的api-server</li>
<li>./objs/ffmpeg/bin/ffmpeg SRS转码用的FFMPEG，DEMO推流也是用它</li>
<li>./objs/lib/srs_librtmp.a SRS提供的客户端库，参考<a href="https://github.com/simple-rtmp-server/srs/wiki/v2_CN_SrsLibrtmp">srs-librtmp</a>
</li>
<li>./objs/nginx/html/players SRS的DEMO的静态页面，当没有开启HttpCallback时</li>
</ul>

<h2>
<a id="user-content-配置参数说明" class="anchor" href="#%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%E8%AF%B4%E6%98%8E" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>配置参数说明</h2>

<p>SRS的配置(configure)参数说明如下：</p>

<ul>
<li>--help 配置的帮助信息</li>
<li>--with-ssl 添加ssl支持，ssl用来支持复杂握手。参考：<a href="v1_CN_RTMPHandshake">RTMP Handshake</a>。</li>
<li>--with-hls 支持HLS输出，将RTMP流切片成ts，可用于支持移动端HLS（IOS/Android），不过PC端jwplayer也支持HLS。参考：<a href="v2_CN_DeliveryHLS">HLS</a>
</li>
<li>--with-hds 支持HDS输出，OSMF可以播放HDS流。参考：<a href="v2_CN_DeliveryHDS">HDS</a>
</li>
<li>--with-dvr 支持将RTMP流录制成FLV。参考：<a href="v2_CN_DVR">DVR</a>
</li>
<li>--with-nginx 编译nginx，使用nginx作为web服务器分发HLS文件，以及demo的静态页等。</li>
<li>--with-http-callback 支持http回调接口，用于认证，统计，事件处理等。参考：<a href="v2_CN_HTTPCallback">HTTP callback</a>
</li>
<li>--with-http-api 打开HTTP管理接口。参考：<a href="v2_CN_HTTPApi">HTTP API</a>
</li>
<li>--with-http-server 打开内置HTTP服务器，支持分发HTTP流。参考：<a href="v2_CN_HTTPServer">HTTP Server</a>
</li>
<li>--with-stream-caster 打开StreamCaster输入流协议转换功能。参考：<a href="v2_CN_Streamer">Stream Caster</a>
</li>
<li>--with-ffmpeg 编译转码/转封装/采集用的工具FFMPEG。参考：<a href="v2_CN_FFMPEG">FFMPEG</a>
</li>
<li>--with-transcode 直播流转码功能。需要在配置中指定转码工具。参考：<a href="v2_CN_FFMPEG">FFMPEG</a>
</li>
<li>--with-ingest 采集文件/流/设备数据，封装为RTMP流后，推送到SRS。参考：<a href="v1_CN_Ingest">Ingest</a>
</li>
<li>--with-stat 是否开启数据统计功能，SRS可以采集cpu/内存/网络/磁盘IO等数据，共监控系统通过http-api获取。（目前osx不支持）。</li>
<li>--with-research 是否编译research目录的文件，research目录是一些调研，譬如ts info是做HLS时调研的ts标准。和SRS的功能没有关系，仅供参考。</li>
<li>--with-utest 是否编译SRS的单元测试，默认开启，也可以关闭。</li>
<li>--with-gperf 是否使用google的tcmalloc库，默认关闭。</li>
<li>--with-gmc 是否使用gperf的内存检测，编译后启动srs会检测内存错误。这个选项会导致低性能，只应该在找内存泄漏时才开启。默认关闭。参考：<a href="v1_CN_GPERF">gperf</a>
</li>
<li>--with-gmp 是否使用gperf的内存性能分析，编译后srs退出时会生成内存分析报告。这个选项会导致地性能，只应该在调优时开启。默认关闭。参考：<a href="v1_CN_GPERF">gperf</a>
</li>
<li>--with-gcp 是否启用gperf的CPU性能分析，编译后srs退出时会生成CPU分析报告。这个选项会导致地性能，只应该在调优时开启。默认关闭。参考：<a href="v1_CN_GPERF">gperf</a>
</li>
<li>--with-gprof 是否启用gprof性能分析，编译后srs会生成CPU分析报告。这个选项会导致地性能，只应该在调优时开启。默认关闭。参考：<a href="v1_CN_GPROF">gprof</a>
</li>
<li>--with-librtmp 客户端推流/播放库，参考<a href="v2_CN_SrsLibrtmp">srs-librtmp</a>
</li>
<li>--with-arm-ubuntu12 交叉编译ARM上运行的SRS，要求系统是Ubuntu12。参考<a href="v1_CN_SrsLinuxArm">srs-arm</a>
</li>
<li>--jobs[=N] 开启的编译进程数，和make的-j（--jobs）一样，在configure时可能会编译nginx/ffmpeg等工具，可以开启多个jobs编译，可以显著加速。参考：<a href="v2_CN_Build#wiki-jobs%E5%8A%A0%E9%80%9F%E7%BC%96%E8%AF%91">Build: jobs</a>
</li>
<li>--static 使用静态链接。指定arm编译时，会自动打开这个选项。手动编译需要用户自身打开。参考：<a href="v1_CN_SrsLinuxArm">ARM</a>
</li>
</ul>

<p>预设集：</p>

<ul>
<li>--x86-x64，默认预设集，一般的x86或x64服务器使用。release使用这个配置编译。</li>
<li>--osx，苹果MAC OSX（Darwin）系统下编译，安装好xcode和brew后，可以使用这个选项。</li>
<li>--pi，树莓派预设集，arm的子集。树莓派的release用这个配置编译。</li>
<li>--cubie，在cubieboard下直接编译的选项，使用ubuntu差不多的配置集。</li>
<li>--arm，ubuntu下交叉编译，等价于--with-arm-ubuntu12。release使用这个配置。</li>
<li>--mips，ubuntu下交叉编译，为hiwifi的mips路由器编译。（目前srs在mips上有内存泄漏，2天左右会把路由器跑死）。</li>
<li>--dev，开发选项，尽可能开启功能。</li>
<li>--fast，关闭所有功能，只支持基本RTMP（不支持h264/aac），最快的编译速度。</li>
<li>--pure-rtmp，支持RTMP（支持h264+aac），需要编译ssl。</li>
<li>--rtmp-hls，支持RTMP和HLS，典型的应用方式。还可以加上内置的http服务器（--with-http-server）。</li>
<li>--disable-all, 禁用所有功能，只支持rtmp（vp6）。</li>
<li>--demo，SRS的演示编译选项。</li>
<li>--full，开启SRS所有的功能。</li>
</ul>

<p>专家选项：有可能编译失败，不是专家就不要用这个。</p>

<ul>
<li>--use-sys-ssl 使用系统的ssl，不单独编译ssl（在--with-ssl时有效）。</li>
<li>--export-librtmp-project=&lt;path&gt; 导出srs-librtmp工程到单独的目录。</li>
</ul>