<h1>
<a id="user-content-心跳" class="anchor" href="#%E5%BF%83%E8%B7%B3" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>心跳</h1>

<p>嵌入式设备上，只能运行SRS时，其他的业务系统可能需要知道这个设备的ip等信息，SRS可以以http方式主动汇报给api服务器。</p>

<h2>
<a id="user-content-编译" class="anchor" href="#%E7%BC%96%E8%AF%91" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>编译</h2>

<p>要求编译时支持http-parser，即开启了下面任何一个选项即支持：</p>

<ul>
<li>--with-http-api HTTP接口。</li>
<li>--with-http-server HTTP服务器。</li>
<li>--with-http-callback HTTP回调。</li>
</ul>

<h2>
<a id="user-content-配置" class="anchor" href="#%E9%85%8D%E7%BD%AE" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" role="img" version="1.1" viewbox="0 0 16 16" width="16"><path d="M4 9h1v1h-1c-1.5 0-3-1.69-3-3.5s1.55-3.5 3-3.5h4c1.45 0 3 1.69 3 3.5 0 1.41-0.91 2.72-2 3.25v-1.16c0.58-0.45 1-1.27 1-2.09 0-1.28-1.02-2.5-2-2.5H4c-0.98 0-2 1.22-2 2.5s1 2.5 2 2.5z m9-3h-1v1h1c1 0 2 1.22 2 2.5s-1.02 2.5-2 2.5H9c-0.98 0-2-1.22-2-2.5 0-0.83 0.42-1.64 1-2.09v-1.16c-1.09 0.53-2 1.84-2 3.25 0 1.81 1.55 3.5 3 3.5h4c1.45 0 3-1.69 3-3.5s-1.5-3.5-3-3.5z"></path></svg></a>配置</h2>

<p>在全局配置以下信息即可以开启心跳：</p>

<div class="highlight highlight-source-shell"><pre><span class="pl-c"># heartbeat to api server</span>
<span class="pl-c"># @remark, the ip report to server, is retrieve from system stat,</span>
<span class="pl-c">#       which need the config item stats.network_device_index.</span>
heartbeat {
    <span class="pl-c"># whether heartbeat is enalbed.</span>
    <span class="pl-c"># default: off</span>
    enabled         on<span class="pl-k">;</span>
    <span class="pl-c"># the interval seconds for heartbeat,</span>
    <span class="pl-c"># recommend 0.3,0.6,0.9,1.2,1.5,1.8,2.1,2.4,2.7,3,...,6,9,12,....</span>
    <span class="pl-c"># default: 9.9</span>
    interval        9.3<span class="pl-k">;</span>
    <span class="pl-c"># when startup, srs will heartbeat to this api.</span>
    <span class="pl-c"># @remark: must be a restful http api url, where SRS will POST with following data:</span>
    <span class="pl-c">#   {</span>
    <span class="pl-c">#       "device_id": "my-srs-device",</span>
    <span class="pl-c">#       "ip": "192.168.1.100"</span>
    <span class="pl-c">#   }</span>
    <span class="pl-c"># default: http://127.0.0.1:8085/api/v1/servers</span>
    url             http://127.0.0.1:8085/api/v1/servers<span class="pl-k">;</span>
    <span class="pl-c"># the id of devide.</span>
    device_id       <span class="pl-s"><span class="pl-pds">"</span>my-srs-device<span class="pl-pds">"</span></span><span class="pl-k">;</span>
    <span class="pl-c"># whether report with summaries</span>
    <span class="pl-c"># if true, put /api/v1/summaries to the request data:</span>
    <span class="pl-c">#   {</span>
    <span class="pl-c">#       "summaries": summaries object.</span>
    <span class="pl-c">#   }</span>
    <span class="pl-c"># @remark: optional config.</span>
    <span class="pl-c"># default: off</span>
    summaries       off<span class="pl-k">;</span>
}
<span class="pl-c"># system statistics section.</span>
<span class="pl-c"># the main cycle will retrieve the system stat,</span>
<span class="pl-c"># for example, the cpu/mem/network/disk-io data,</span>
<span class="pl-c"># the http api, for instance, /api/v1/summaries will show these data.</span>
<span class="pl-c"># @remark the heartbeat depends on the network_device_index,</span>
<span class="pl-c">#       for example, the eth0 maybe the device which index is 0.</span>
stats {
    <span class="pl-c"># the index of device ip.</span>
    <span class="pl-c"># we may retrieve more than one network device.</span>
    <span class="pl-c"># default: 0</span>
    network         0<span class="pl-k">;</span>
    <span class="pl-c"># the device name to stat the disk iops.</span>
    <span class="pl-c"># ignore the device of /proc/diskstats if not configed.</span>
    disk            sda sdb xvda xvdb<span class="pl-k">;</span>
}</pre></div>

<p>注意：enabled默认是off的，必须打开才行。</p>

<p>注意：需要配置stats中的设备索引，获取正确的ip。</p>

<p>默认SRS会将设备内网IP(在stats中配置设备的索引)，设备名POST到url指定的地址。</p>