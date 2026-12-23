---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
- /about/
- /about.html
---

<style>
dl {
margin-bottom: 60px; /* 调整这个值以获得合适的间距 */
clear: both;
}

/* 全局文本颜色 */
body {
color: #333; /* 主要文本颜色 */
background-image: url('../images/bg.jpg'); /* 背景图片 */
background-size: cover;
background-position: center;
background-attachment: fixed;
}

/* 链接颜色 */
a {
color: #0066cc; /* 链接颜色 */
}

/* 作者名字颜色 */
strong {
color: #000; /* 作者名字颜色 */
}

/* 年份标题颜色 */
.year-title {
color: #666;
}

/* 会议标签样式 */
.conference-label {
position: absolute;
top: 10px;
left: -5px;
background-color: #2c3e50;  /* 深蓝色背景 */
color: white;  /* 白色文字 */
padding: 6px 12px;
border-radius: 6px;
font-size: 0.95em;
font-weight: 600;
letter-spacing: 0.5px;
box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
z-index: 1;
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
font-style: italic;  /* 添加斜体 */
}

/* 鼠标悬停效果 */
.conference-label:hover {
background-color: #34495e;  /* 悬停时稍微变亮 */
transition: background-color 0.2s ease;
}

dl dt img {
width: 100%; /* 在移动端默认占满宽度 */
aspect-ratio: 2/1; /* 设置宽高比为2:1，即高度为宽度的一半 */
object-fit: cover; /* 确保图片不会被裁剪 */
display: block;
margin: 10px 10px 10px 0px; /* 适当的间距 */

/* 添加美化效果 */
border-radius: 8px; /* 让图片有轻微的圆角 */
border: 2px solid #ddd; /* 添加淡灰色的边框 */
box-shadow: 3px 3px 10px rgba(0, 0, 0, 0.2); /* 添加轻微阴影 */
padding: 5px; /* 给图片一些内边距，让它不贴着边框 */
background-color: #fff; /* 设置背景色，让图片更加干净 */
}

/* 在桌面端（宽度大于768px）时固定宽度 */
@media screen and (min-width: 768px) {
dl dt img {
width: 350px;
}
}

dl dt {
position: relative;
}

hr {
border: 1px solid #ebebeb; /* 调整分隔线的颜色和样式 */
/* margin: 10px;  */
clear: both; 
}

dl dd {
margin-top: 5px; 
margin-bottom: 5px;
}

dl dd strong {
font-weight: bold;
color: black;
}

.co-first {
color: red;
}

.down {
transform: rotate(180deg);
}

/* 教育和工作经历卡片样式 */
.experience-card, .education-card {
display: flex;
align-items: center;
gap: 25px;
margin-bottom: 30px;
padding: 20px;
background: #f8f9fa;
border-radius: 12px;
transition: all 0.3s ease;
border: 1px solid #e9ecef;
}

.experience-card:hover, .education-card:hover {
transform: translateY(-3px);
box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
border-color: #dee2e6;
}

.experience-info, .education-info {
flex: 1;
}

.experience-logo, .education-logo {
flex-shrink: 0;
width: 100px;
height: 100px;
display: flex;
align-items: center;
justify-content: center;
background: white;
border-radius: 10px;
padding: 10px;
box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.experience-logo img, .education-logo img {
width: 100%;
height: 100%;
object-fit: contain;
}

.experience-title, .education-title {
font-size: 1.2em;
margin-bottom: 8px;
color: #2c3e50;
}

.experience-title a, .education-title a {
color: #2c3e50;
text-decoration: none;
transition: color 0.3s ease;
}

.experience-title a:hover, .education-title a:hover {
color: #3498db;
}

.experience-role, .education-role {
color: #666;
font-style: italic;
margin-bottom: 5px;
}

.experience-topics, .education-topics {
color: #666;
font-style: italic;
}

.section-title {
font-size: 1.8em;
color: #2c3e50;
margin: 40px 0 20px;
padding-bottom: 10px;
border-bottom: 2px solid #ecf0f1;
}

/* 奖学金和荣誉部分样式 */
.honors-list {
list-style: none;
padding: 0;
}

.honors-list li {
margin-bottom: 15px;
padding: 15px 20px;
background: #f8f9fa;
border-radius: 8px;
border-left: 4px solid #3498db;
transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.honors-list li:hover {
transform: translateX(5px);
box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.honors-list li strong {
color: #2c3e50;
}

.honors-list li a {
color: #3498db;
text-decoration: none;
transition: color 0.3s ease;
}

.honors-list li a:hover {
color: #2980b9;
}

/* 服务部分样式 */
.service-section {
margin-bottom: 30px;
}

.service-section h3 {
color: #2c3e50;
font-size: 1.3em;
margin: 25px 0 15px;
padding-bottom: 8px;
border-bottom: 2px solid #ecf0f1;
}

.service-list {
list-style: none;
padding: 0;
}

.service-list li {
margin-bottom: 12px;
padding: 12px 15px;
background: #f8f9fa;
border-radius: 6px;
transition: transform 0.3s ease;
}

.service-list li:hover {
transform: translateX(5px);
}

.service-list li a {
color: #3498db;
text-decoration: none;
transition: color 0.3s ease;
}

.service-list li a:hover {
color: #2980b9;
}
</style>

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>


I am currently a postdoctoral fellow at the University of British Columbia and am fortunate to work with <a href="https://people.ece.ubc.ca/~vleung/">Prof. Victor C. M. Leung</a> and <a href="https://www.ece.ubc.ca/~zjanew/">Prof. Jane Wang</a>. I received my Ph.D. degree from the University of Hong Kong in 2026, where I was advised by  <a href="https://ece.hku.hk/people/echngai/">Prof. Edith C. H. Ngai</a> and co-advised by  <a href="https://xjqi.github.io/">Prof. Xiaojuan Qi</a>.

I have extensive research experience and a strong publication record in recommendation and graph learning. I have also explored multimodal understanding and the application of graph-based methods to downstream tasks, with several publications in these areas. Currently, I am actively pursuing new directions in graph learning for scientific discovery and generative recommendation.

I look forward to academic collaborations and enjoy making new friends.

Feel free to contact me via <a href="mailto:jinfeng@connect.hku.hk">Email</a> or <a href="https://Jinfeng-Xu.github.io/images/WeChat.jpeg">WeChat</a>. 

<hr>
# 🔥 News

<div style="max-height: 350px; overflow-y: auto; padding: 20px; background: #f8f9fa; border-left: 4px solid #2c3e50; margin: 0px 0;">
<style>
/* 为 Webkit 浏览器（Chrome, Safari, Edge）设置滚动条样式 */
div::-webkit-scrollbar {
width: 8px;
}

div::-webkit-scrollbar-track {
background: #e9ecef;
border-radius: 4px;
}

div::-webkit-scrollbar-thumb {
background: #2c3e50;
border-radius: 4px;
}

div::-webkit-scrollbar-thumb:hover {
background: #1a252f;
}

/* 为 Firefox 设置滚动条样式 */
div {
scrollbar-width: thin;
scrollbar-color: #2c3e50 #e9ecef;
}
</style>

<ul style="list-style-type: none; padding-left: 0; margin: 0;">
<li><em>2026.12:</em> 📚️ I serve as a <strong>Guest Editor</strong> for <strong>IEEE Internet of Things Journal (IoTJ) - Special Issue on Swarm AI for the Internet of Things: Multi-Device Cooperation, Distributed Node Coordination, and Collective Intelligence</strong>. </li>
<li><em>2026.12:</em> 🎉 One paper on federated graph learning has been accepted by <strong>ICLR 2027</strong>! </li>
<li><em>2026.12:</em> 🎉 Four collaborative papers have been accepted by <strong>ICLR 2027</strong>. Congratulations to <strong>Jinze Li</strong>, <strong>Jianheng Tang</strong>, <strong>Wenhao Yuan</strong>, and <strong>Shujie Li</strong>! </li>
<li><em>2026.12:</em> 🎉 One paper on LLM-based recommendation has been accepted by <strong>AAAI 2027 (<font color="red">Oral</font>)</strong>! </li>
<li><em>2026.12:</em> 🎉 One collaborative paper has been accepted by <strong>AAAI 2027</strong>. Congratulations to <strong>Wenhao Yuan</strong>! </li>  
<li><em>2026.11:</em> 📚️ I serve as a reviewer for <strong>WWW 2027</strong>. </li>
<li><em>2026.11:</em> 🎉 One paper on generative recommendation has been accepted by <strong>KDD 2027</strong>! </li>
<li><em>2026.11:</em> 🎉 Two papers on mutlimodal recommendation and recommender agent have been accepted by <strong>WSDM 2027 (one main (<font color="red">Oral</font>) and one findings)</strong>! </li>
<li><em>2026.10:</em> 🎉 One collaborative paper has been accepted by <strong> IEEE Transactions on Information Forensics and Security (TIFS)</strong>. Congratulations to <strong>Shuo Yang</strong>! </li>  
<li><em>2026.09:</em> 🎉 One collaborative paper has been accepted by <strong>NeurIPS 2026 (<font color="red">Spotlight</font> - Top 3.7% of all accepted papers)</strong>. Congratulations to <strong>Jinze Li</strong>! </li>  
<li><em>2026.09:</em> 📚️ I serve as a reviewer for <strong>VLDB Journal (VLDBJ)</strong>. </li>
<li><em>2026.09:</em> 🎉 One conference extension paper on mutlimodal recommendation has been accepted by <strong>ACM Transactions on Recommender Systems (TORS - Highlights of SIGIR 25)</strong>! </li>
<li><em>2026.09:</em> 📚️ I serve as a reviewer for <strong>ICLR 2027</strong>. </li>
<li><em>2026.08:</em> 🎉 Two collaborative papers have been accepted by <strong>EMNLP 2026 (one main and one findings)</strong>. Congratulations to <strong>Weijie Liu</strong> and <strong>Wenhao Yuan</strong>! </li>
<li><em>2026.08:</em> 📚️ I serve as a reviewer for <strong>IEEE Internet of Things Journal (IoTJ)</strong>. </li>
<li><em>2026.08:</em> 🎉 Two collaborative papers have been accepted by <strong>CIKM 2026</strong>. Congratulations to <strong>Wenhao Yuan</strong> and <strong>Shujie Li</strong>! </li>
<li><em>2026.08:</em> 🎉 One paper on recommendation has been accepted by <strong>CIKM 2026</strong>! </li>
<li><em>2026.08:</em> 📚️ I serve as a reviewer for <strong>Information Fusion (INFFUS)</strong>. </li>
<li><em>2026.08:</em> 📚️ I serve as a reviewer for <strong>KDD 2027 (Cycle 1)</strong>. </li>
<li><em>2026.07:</em> 🎉 One paper on mutlimodal recommendation has been accepted by <strong>ACM MM 2026</strong>! </li>
<li><em>2026.06:</em> 📚️ I serve as a PC member for <strong>AAAI 2027</strong>. </li>
<li><em>2026.06:</em> 🎉 One collaborative paper has been accepted by <strong>ECCV 2026</strong>. Congratulations to <strong>Wenhao Yuan</strong>! </li>  
<li><em>2026.05</em> 🎉 Our SIGIR 2025 paper (COHESION) was ranked by Paper Digest as the <strong>Top-11 Most Influential Paper</strong> among 345 accepted papers. (<a href="https://www.paperdigest.org/2026/03/most-influential-sigir-papers-2026-03-version/" target="_blank" rel="noopener noreferrer">Source</a>)</li>
<li><em>2026.05</em> 🎉 Our CIKM 2025 paper (FourierKAN-GCF) was ranked by Paper Digest as the <strong>Top-3 Most Influential Paper</strong> among 628 accepted papers. (<a href="https://www.paperdigest.org/2026/03/most-influential-cikm-papers-2026-03-version/" target="_blank" rel="noopener noreferrer">Source</a>)</li>
<li><em>2026.05:</em> 📚️ I serve as a reviewer for <strong>International Journal of Human-Computer Interaction (HIHC)</strong>. </li>
<li><em>2026.05:</em> 🎉 One collaborative paper has been accepted by <strong>ICML 2026</strong>. Congratulations to <strong>Jian Chen</strong>! </li>  
<li><em>2026.04:</em> 📚️ I serve as a reviewer for <strong>IEEE Transactions on Computational Social System (TCSS)</strong>. </li>
<li><em>2026.04:</em> 🎉 Two collaborative papers have been accepted by <strong>ACL 2026 (main)</strong>. Congratulations to <strong>Jinze Li</strong> and <strong>Wenhao Yuan</strong>! </li>
<li><em>2026.04:</em> 🎉 One paper on mutlimodal recommendation has been accepted by <strong>SIGIR 2026 (<font color="red">Oral</font>)</strong>! </li>
<li><em>2026.04:</em> 🎉 One conference extension paper on mutlimodal recommendation has been accepted by <strong>ACM Transactions on Recommender Systems (TORS - Highlights of RecSys 25)</strong>! </li>
<li><em>2026.03:</em> 🎉 One paper supervised by me as the corresponding author has been accepted by <strong>CVPR 2026 (findings)</strong>. Congratulations to <strong>Ge Wang</strong>! </li>
<li><em>2026.03:</em> 📚️ I serve as a reviewer for <strong>Neural Networks (NEUNET)</strong>. </li>
<li><em>2026.03:</em> 📚️ I serve as a reviewer for <strong>Expert Systems With Applications (ESWA)</strong>. </li>
<li><em>2026.03:</em> 📚️ I serve as a reviewer for <strong>ACM MM 2026</strong>. </li>
<li><em>2026.03:</em> 📚️ I serve as a reviewer for <strong>ECCV 2026</strong>. </li>
<li><em>2026.03:</em> 📚️ I serve as a reviewer for <strong>IEEE Transactions on Big Data (TBD)</strong>. </li>
<li><em>2026.02:</em> 🎉 One paper on mutlimodal sequential recommendation has been accepted by <strong>ICDE 2026  (<font color="red">Oral</font>)</strong>! </li>
<li><em>2026.02:</em> 📚️ I serve as a PC member for <strong>ICMR 2026</strong>. </li>
<li><em>2026.02:</em> 📚️ I serve as a PC member for <strong>SIGIR 2026</strong>. </li>
<li><em>2026.01:</em> 📚️ I serve as a reviewer for <strong>KDD 2026 (Cycle 2)</strong>. </li>
<li><em>2026.01:</em> 🎉 Two collaborative papers have been accepted by <strong>ICLR 2026</strong>. Congratulations to <strong>Jinze Li</strong> and <strong>Jianheng Tang</strong>! </li>
<li><em>2026.01:</em> 📚️ I serve as a reviewer for <strong>ICML 2026</strong>. </li>
<li><em>2026.01:</em> 📚️ I serve as a reviewer for <strong>IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)</strong>. </li>
<li><em>2025.12:</em> 📚️ I serve as a reviewer for <strong>Information Processing and Management (IPM)</strong>. </li>
<li><em>2025.12:</em> 🎉 One paper on group recommendation has been accepted by <strong>ACM Transactions on Information Systems (TOIS)</strong>! </li>
<li><em>2025.11:</em> 📚️ I serve as a reviewer for <strong>Neurocomputing (NEUCOM)</strong>. </li>
<li><em>2025.11:</em> 📚️ I serve as a reviewer for <strong>Pattern Recognition (PR)</strong>. </li>
<li><em>2025.11:</em> 🎉 Two papers on universal graph prompt tuning and mutlimodal recommendation have been accepted by <strong>KDD 2026 (including one  (<font color="red">Oral</font>))</strong>! </li>
<li><em>2025.11:</em> 📚️ I serve as a reviewer for <strong>Kwowledge-Based System (KBS)</strong>. </li>
<li><em>2025.11:</em> 📚️ I serve as a reviewer for <strong>IEEE Wireless Communications (IEEE WCM)</strong>. </li>
<li><em>2025.11:</em> 📚️ I serve as a reviewer for <strong>WWW 2026 (Full, Short, Web4Good Tracks)</strong>. </li>
<li><em>2025.11:</em> 🎈 Honored to provide a presentation seminar at Hanyang University. Grateful to <strong>Prof. Sang-Wook Kim</strong> for the invitation! </li>
<li><em>2025.11:</em> 🎉 One paper on multimodal personalized clustering has been accepted by <strong>AAAI 2026</strong>! </li>
<li><em>2025.10:</em> 📚️ I serve as a reviewer for <strong>ICLR 2026</strong>. </li>
<li><em>2025.10:</em> 📚️ I serve as a reviewer for <strong>ACM Transactions on Knowledge Discovery from Data (ACM TKDD)</strong>. </li>
<li><em>2025.10:</em> 📚️ I serve as a reviewer for <strong>ACM Transactions on Internet Technology (ACM TOIT)</strong>. </li>
<li><em>2025.10:</em> 🌐 My new personal academic homepage is now online.</li>
<li><em>2023.09-2025.10:</em> 🎈 I have published more than 10 papers in top-tier conferences and journals as the first author, including 1 KDD (<font color="red">Oral</font>), 2 SIGIR (<font color="red">Oral</font>), 1 ACM MM, 1 RecSys (Spotlight Oral), 3 CIKM (including two <font color="red">Oral</font>), 1 AAAI, 1 ICASSP, 1 TKDE, 1 TOIS, 1 TMM, and 1 Information Fusion. </li>
<li><em>2023.09-2025.10:</em> 🎈 I have also contributed as a co-author to many outstanding works, including NDSS, TDSC, KDD, IROS (Oral), etc. </li>
<li><em>2023.09-2025.10:</em> 📚️ I have served as a reviewer for over 10 top-tier conferences (e.g., ICLR, NeurIPS, KDD, SIGIR, etc.) and 5 top-tier journals (e.g., TKDE, TOIS, TII, TIT, etc.). Additionally, I was honored as an Outstanding Reviewer and invited as a Session Chair at KDD 2025. </li>
</ul>












</div>

<br/>

<hr>
# 📝 Selected Publications ([Full List](https://scholar.google.com/citations?user=-8eQo3UAAAAJ&hl=en))
**# indicates the authors with equal contributions, and * indicates the corresponding authors.**

<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/BPBC.png">
<span class="conference-label">AAAI 2027 (<font color="red">Oral</font>)</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2612.08653"><strong>Base-Preserving Boundary Calibration for LLM-Enhanced Sequential Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu *</strong>, Zheyu Chen, Ziyue Peng, Zheng Lin, Jing Yang, Zhengru Fang, Shuo Yang, Jinze Li, Wenhao Yuan, Jian Chen, and Victor Leung</dd>
<dd> The Association for the Advancement of Artificial Intelligence (<strong>AAAI</strong>), 2027</dd>
</dl>


<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/SCOPE.png">
<span class="conference-label">KDD 2027</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2612.01572"><strong>Semantic IDs Are Interfaces: Stability-Constrained Evolution for
Continual Generative Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu *</strong>, Zheyu Chen, Ziyue Peng, Shuo Yang, Jinze Li, Jian Chen, Wenhao Yuan, Shujie Li, and Victor Leung</dd>
<dd> ACM SIGKDD Conference on Knowledge Discovery and Data Mining (<strong>KDD</strong>), 2027</dd>
</dl>



<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/BRAVE.png">
<span class="conference-label">WSDM 2027 (<font color="red">Oral</font>)</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2611.19847v1"><strong>Reflection Is Not Always Worth It: Budgeted Reflection Allocation for Recommendation Agents</strong></a></dd>
<dd><strong>Jinfeng Xu *</strong>, Zheyu Chen, Ziyue Peng, Jianheng Tang, Zheng Lin, Wenhao Yuan, Jian Chen, Shujie Li, and Victor Leung</dd>
<dd> ACM International Conference on Web Search and Data Mining (<strong>WSDM</strong>), 2027</dd>
</dl>


<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/DIGCN.png">
<span class="conference-label"> WSDM 2027 </span>
</dt>
<dd><a href="https://arxiv.org/pdf/2611.19974v1"><strong>Take a Step Back: A Dual-Granularity Raw Feature Empowered Intermediate Fusion Graph Convolutional Network for Multimodal Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Shuo Yang, Jinze Li, Wenhao Yuan, Ziyue Peng, Puzhen Wu, Shujie Li, Jian Chen, Zheng Lin, Edith Ngai</dd>
<dd> ACM International Conference on Web Search and Data Mining (<strong>WSDM</strong>), 2027</dd>
</dl>



<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/IIMRec.png">
<span class="conference-label">ACM MM 2026</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2607.24607"><strong>One Graph, Multiple Gains: Single High-Quality Item-Item Graph for Multimodal Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Ziyue Peng, Shuo Yang, Jinze Li, Zewei Liu, Shujie Li, Yipeng Du, and Edith Ngai</dd>
<dd> ACM International Conference on Multimedia (<strong>ACM MM</strong>), 2026</dd>
</dl>



<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/SG-URInit.png">
<span class="conference-label">SIGIR 2026 (<font color="red">Oral</font>)</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2604.14839"><strong>Well Begun is Half Done: Training-Free and Model-Agnostic Semantically Guaranteed User Representation Initialization for Multimodal Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Shuo Yang, Jinze Li, Hewei Wang, Jianheng Tang, Wei Wang, Xiping Hu, and Edith Ngai</dd>
<dd> ACM International Conference on Research and Development in Information Retrieval (<strong>SIGIR</strong>), 2026</dd>
</dl>



<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/CAMMSR.png">
<span class="conference-label">ICDE 2026 (<font color="red">Oral</font>)</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2603.04320"><strong>CAMMSR: Category-Guided Attentive Mixture of Experts for Multimodal Sequential Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Shuo Yang, Jinze Li, Hewei Wang, Yijie Li, Jianheng Tang, Yunhuai Liu, and Edith Ngai</dd>
<dd> IEEE International Conference on Data Engineering (<strong>ICDE</strong>), 2026 </dd>
</dl>



<hr>

<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/DGGVAE.png">
<span class="conference-label">TOIS 2026</span>
</dt>
<dd><a href="https://dl.acm.org/doi/pdf/10.1145/3785145"><strong>DGGVAE: Dual-Granularity Graph Variational Auto-Encoder for Group Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Jinze Li, Shuo Yang, Wei Wang, Hewei Wang, Yijie Li, Xiping Hu, and Edith Ngai</dd>
<dd> ACM Transactions on Information Systems (<strong>TOIS</strong>), 2026</dd>
</dl>


<hr>

<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/LEAP.png">
<span class="conference-label">KDD 2026</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2512.08763"><strong>Learning and Editing Universal Graph Prompt Tuning via Reinforcement Learning</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Shuo Yang, Jinze Li, Hewei Wang, Yijie Li, and Edith Ngai</dd>
<dd> ACM SIGKDD Conference on Knowledge Discovery and Data Mining (<strong>KDD</strong>), 2026</dd>
</dl>


<hr>
<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/VI-MMRec.png">
<span class="conference-label">KDD 2026 (<font color="red">Oral</font>)</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2512.08702"><strong>VI-MMRec: Similarity-Aware Training Cost-free Virtual User-Item Interactions for Multimodal Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Shuo Yang, Jinze Li, Zitong Wan, Hewei Wang, Weijie Liu, Yijie Li, and Edith Ngai</dd>
<dd> ACM SIGKDD Conference on Knowledge Discovery and Data Mining (<strong>KDD</strong>), 2026</dd>
</dl>



<hr>


<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/Multi-DProxy.png">
<span class="conference-label">AAAI 2026</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2511.07274"><strong>Multi-modal Dynamic Proxy Learning for Personalized Multiple Clustering</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Shuo Yang, Jinze Li, Ziyue Peng, Zewei Liu, Hewei Wang, Jiayi Zhang, and Edith Ngai</dd>
<dd> The Association for the Advancement of Artificial Intelligence (<strong>AAAI</strong>), 2026</dd>
</dl>


<hr>



<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/MRS-Survey.png">
<span class="conference-label">TMM 2026</span>
</dt>
<dd><a href="https://ieeexplore.ieee.org/abstract/document/11417257"><strong>A Survey on Multimodal Recommender Systems: Recent Advances and Future Directions</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Shuo Yang, Jinze Li, Wei Wang, Xiping Hu, Steven Hoi, and Edith Ngai</dd>
<dd> IEEE Transactions on Multimedia (<strong>TMM</strong>), 2026</dd>
</dl>

<hr>

<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/BSAM.png">
<span class="conference-label">TKDE 2025</span>
</dt>
<dd><a href="https://ieeexplore.ieee.org/abstract/document/11154965"><strong>Enhancing Robustness and Generalization Capability for Multimodal Recommender Systems via Sharpness-Aware Minimization</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Jinze Li, Shuo Yang, Wei Wang, Xiping Hu, Raymond Chi-Wing Wong, and Edith Ngai</dd>
<dd> IEEE Transactions on Knowledge and Data Engineering (<strong>TKDE</strong>), 2025</dd>
</dl>

<hr>

<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/FourierKAN.png">
<span class="conference-label">CIKM 2025</span>
</dt>
<dd><a href="https://arxiv.org/abs/2406.01034"><strong>Enhancing Graph Collaborative Filtering with FourierKAN Feature Transformation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Jinze Li, Shuo Yang, Wei Wang, Xiping Hu, and Edith Ngai</dd>
<dd> ACM International Conference on Information and Knowledge Management (<strong>CIKM</strong>), 2025</dd>
</dl>

<hr>
<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/HPMRec.png">
<span class="conference-label">CIKM 2025 (<font color="red">Oral</font>)</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2508.10753"><strong>Hypercomplex Prompt-aware Multimodal Recommendation</strong></a></dd>
<dd>Zheyu Chen #, <strong>Jinfeng Xu #</strong>, Hewei Wang, Shuo Yang, Zitong Wan and Haibo Hu</dd>
<dd> ACM International Conference on Information and Knowledge Management (<strong>CIKM</strong>), 2025</dd>
</dl>


<hr>
<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/FastMMRec.png">
<span class="conference-label">ACM MM 2025 </span>
</dt>
<dd><a href="https://www.arxiv.org/pdf/2507.18489"><strong>The Best is Yet to Come: Graph Convolution in the Testing Phase for Multimodal Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Shuo Yang, Jinze Li, and Edith Ngai</dd>
<dd> ACM International Conference on Multimedia (<strong>ACM MM</strong>), 2025</dd>
</dl>


<hr>
<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/NLGCL.png">
<span class="conference-label">RecSys 2025 (<font color="red">Spotlight Oral</font>)</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2507.07522"><strong>NLGCL: Naturally Existing Neighbor Layers Graph Contrastive Learning for Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Shuo Yang, Jinze Li, Hewei Wang, Wei Wang, Xiping Hu, and Edith Ngai</dd>
<dd> ACM Conference on Recommender Systems (<strong>RecSys</strong>), 2025</dd>
</dl>


<hr>
<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/MDVT.png">
<span class="conference-label">KDD 2025 (<font color="red">Oral</font>)</span>
</dt>
<dd><a href="https://arxiv.org/abs/2505.16665"><strong>MDVT: Enhancing Multimodal Recommendation with Model-Agnostic Multimodal-Driven Virtual Triplets</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Jinze Li, Shuo Yang, Hewei Wang, Yijie Li, Mengran Li, Puzhen Wu, and Edith Ngai</dd>
<dd> ACM SIGKDD Conference on Knowledge Discovery and Data Mining (<strong>KDD</strong>), 2025</dd>
</dl>


<hr>
<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/COHESION.png">
<span class="conference-label">SIGIR 2025 (<font color="red">Oral</font>)</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2504.04452"><strong>COHESION: Composite Graph Convolutional Network with Dual-Stage Fusion for Multimodal Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Wei Wang, Xiping Hu, Sang-Wook Kim, and Edith Ngai</dd>
<dd> ACM International Conference on Research and Development in Information Retrieval (<strong>SIGIR</strong>), 2025</dd>
</dl>


<hr>

<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/WeightedGCL.png">
<span class="conference-label">SIGIR 2025</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2504.04443"><strong>Squeeze and Excitation: A Weighted Graph Contrastive Learning for Collaborative Filtering</strong></a></dd>
<dd>Zheyu Chen, <strong>Jinfeng Xu  *</strong>, Yutong Wei, and Ziyue Peng</dd>
<dd> ACM International Conference on Research and Development in Information Retrieval (<strong>SIGIR</strong>), 2025</dd>
</dl>

<hr>

<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/MENTOR.png">
<span class="conference-label">AAAI 2025</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2402.19407"><strong>MENTOR: Multi-level Self-supervised Learning for Multimodal Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Shuo Yang, Jinze Li, Hewei Wang, and Edith Ngai</dd>
<dd> The Association for the Advancement of Artificial Intelligence (<strong>AAAI</strong>), 2025</dd>
</dl>

<hr>


<dl>
<dt><img align="left" width="100"
hspace="10" wspace="20" src="../images/AlignGroup.png">
<span class="conference-label">CIKM 2024 (<font color="red">Oral</font>)</span>
</dt>
<dd><a href="https://arxiv.org/pdf/2504.04452"><strong>AlignGroup: Learning and Aligning Group Consensus with Member Preferences for Group Recommendation</strong></a></dd>
<dd><strong>Jinfeng Xu</strong>, Zheyu Chen, Jinze Li, Shuo Yang, Hewei Wang, and Edith Ngai</dd>
<dd>ACM International Conference on Information and Knowledge Management (<strong>CIKM</strong>), 2024</dd>
</dl>
<hr>
# 🎖 Honors and Awards
- CIKM'25 Top-3 Most Influential Paper (3/628)
- SIGIR'25 Top-11 Most Influential Paper (11/345)
- RecSys'25 Spotlight Oral
- KDD'25 Outstanding Reviewer (Top 10%)
<hr>
# 📖 Educations
<div class="education-card">
<div class="education-info">
<div class="education-title">
 <strong>2023.09 - 2026.06 </strong><br/>
 PhD, University of Hong Kong
</div>
</div>
<div class="education-logo">
<img src="../images/HKU-logo.png" alt="University of Hong Kong" />
</div>
</div> 
<hr>
# 🙌 Other
<div style="display: flex; gap: 16px; justify-content: center; align-items: stretch; margin-top: 20px;">
  <img src="images/contact1.png" style="display: block; width: calc(50% - 8px); height: auto;"/>
  <img src="images/contact2.png" style="display: block; width: calc(50% - 8px); height: auto;"/>
</div>

<p style="margin-top: 20px; text-align: center;">
  <a
    href="{{ '/offer/' | relative_url }}"
    style="color: transparent; text-decoration: none; padding: 4px 8px;"
    onmouseover="this.style.backgroundColor='#2563eb'; this.style.color='white';"
    onmouseout="this.style.backgroundColor='transparent'; this.style.color='transparent';"
  >Offer Page</a>
</p>
