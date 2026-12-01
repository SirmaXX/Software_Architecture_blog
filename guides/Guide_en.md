


## Education and roadmap
We are now in a period where specialization in computer science and IT professions keeps increasing, and products are far more detailed than they were 5-6 years ago (there is hardly an institution left that isn't developing artificial intelligence).
However, when you are the one at the very beginning, you have to manage many processes with small teams [if you have the means, working with an expert in each field is of course much better]. Even if you use artificial intelligence and/or chatbots, you need end-to-end knowledge. Of course, I have to assume you already have expertise in some area, but I have prepared a small guide to help you see the big picture.


<b style="color:red">If you have questions or need help, you can send me an email or a message. I will enrich this guide with example cases as I find time.</b>

## Project Management and requirements analysis

## Requirements analysis
If your institution has a business analyst, a product manager or a dedicated unit, they will guide you anyway.<br>
If you don't have such an employee, at least talk to the customer with a software developer/producer mindset. <br>
In most institutions/organizations, code is written blindly before the requirements are understood.

<h3 style="color:red"> If you can't do anything else, ask the customer about their needs! </h3>
Let me share the simplest requirements-gathering process you can follow.

1.  Ask the customer about their needs and observe the workplace. (This is the step that usually gets skipped.)
2.  Research the field your customer works in.
3.  Research the competitors and alternative versions of the project you are working on. Write down the features those products have.
4.  Include the needs you may face in the future in the requirements list as well.

<b>If you define the requirements well, 60% of your work will already be done!</b>

##  Project document
Preparing SDD (software development document) documents for your projects will benefit you, because by gathering the requirements and the entire process of the software to be developed in one place, it will make your development process shorter and of higher quality.

### Choice of development environment
The development environment depends on the team's ability to adapt. Let's take web services and web development as the default case. At the most basic level, you can make a reasonably sound decision by asking these questions.<br>
1. The front-end frameworks most used by the people on the team
2. The back-end frameworks most used by the people on the team
3. The database systems most used by the people on the team <br>

The law of large numbers usually works :) .</br>However, if you want to decide based on disagreements or specific needs, here are my personal recommendations.

#### Frontend framework and library selection
1. If you have static pages or only a few pages: a simple Bootstrap (or any CSS library) plus a few libraries like jQuery will be enough. You can fetch and send data with simple AJAX requests (by building a monolith structure).

2. If your components and screens are constantly being renewed and you have a multi-layered structure with many pages, or many services living together, my choice would be the Svelte framework.

#### Backend framework and library selection
These recommendations come entirely from my personal experience.
1. If you want to develop games and there is a lot of asynchronous processing: nodejs-express
2. If I'm going to develop an analytics service or a microservice: FastAPI
3. If I'm going to develop simple CRUD tasks or a small project: Flask microframework
would be the sensible choice.




## Software development resources
As a software architect & full stack developer, if you want to see the wide picture of software development or find your own gaps, these resources will be very useful for you.
1. https://www.youtube.com/watch?v=m8Icp_Cid5o&t=4s
2. https://www.youtube.com/watch?v=F2FmTdLtb_4&t=2600s
3. Master Software Architecture: A Pragmatic Guide - Maciej "MJ" Jedrzejewski
4. The Self-Taught Programmer: The Definitive Guide to Programming Professionally - Cory Althoff
5. https://kurumsaljava.com/2009/01/15/bizimalemcom-bir-sistemin-tasarlanis-hikayesi/ An end-to-end project; you should definitely read this blog.

6. https://bytebytego.com/guides/the-ultimate-software-architect-knowledge-map/
7. https://www.linkedin.com/pulse/t%C3%BCrkiye-siber-dayan%C4%B1kl%C4%B1l%C4%B1kta-nerede-geride-kal%C4%B1r-ekin-yeg%C3%BCl-mmhaf/

8. https://lnkd.in/p/dn76uJvW


### Software development process practice

<img src="images/tr_images/mimari.gif">

If you are a junior developer, or if you have spent too much time in a single field, I'd like you to do this exercise or build a project. It will help you a lot in understanding what the end-to-end process looks like.<br>
Note: No language models, Claude or similar tools allowed.

1. Research the field you will build the software for. Talk to people who work in that profession.

2. Prepare a software development document.
3. Buy a domain and a VPS.
4. Develop a monolith, a few-layered application, or a few microservices.
5. Set up a web server.
6. Connect this service to the web server. Try to reach your application through the domain.
7. Examine the logs on your own server.
8. Run your tests.
If you run this entire process yourself, your horizons will broaden. There is no shortcut here, but I have listed tools you can easily use in the "Usable platforms and applications" section.



## Data Science resources
Even if you have no background in data, I am sharing a few tutorials with sample projects so you can get some ideas about what you can do with data. You will be able to judge how to make use of the data you have. (Of course, you need basic knowledge of statistics.)
1. https://www.youtube.com/watch?v=JwSS70SZdyM&list=PLWKjhJtqVAblQe2CCWqV4Zy3LY01Z8aF1
2. https://www.youtube.com/watch?v=o6vbe5G7xNo
3. The Machine Learning Solutions Architect Handbook: Practical strategies and best practices on the ML lifecycle, system design - David Ping

The reason I added this field separately is this: at the end of the day, your customers will want to work with metrics like KPI and ROI. As another example, imagine you are a team lead at an e-commerce company. By doing basket analysis, you can organize your product variety and campaigns. In the end, you will also need to communicate with your data scientist or statistician colleagues.



## Preparing a Data Warehouse / Data engineering
At this stage I will touch on a few basic points; in addition, I have listed the tools you can use in the "Usable platforms and applications" section. Our goal here is to collect, clean and use our data in the most efficient way.
### ETL Process
ETL is the process in which we collect our data, process it and make it available for use.

 <img src="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*egIjQVejhHPAy5PVlCV55w.png">

#### Extract
Extract is the process of collecting data from sources such as web scraping, APIs, logs, sensors, etc., and saving it.
The easiest way to do this is to create a cronjob that runs a Python script and keeps saving the data.

To use the data at an analytical level, you can use PostgreSQL or ClickHouse.
#### Transform
While the extracted data is being saved, or through a client, it goes through a cleaning stage and is put into an organized form. Typical operations are:
1. Normalizing the format of the incoming data. For example, the date of the incoming data is formatted and/or a save date is added (YYYY-MM-DD).
2. Cleaning the incoming data of ASCII, Sanskrit, etc. characters.


#### Load
This is the stage where we use the data. Whether you use it for reporting, data analytics or training a machine learning model depends on your needs. The stage where we load the prepared data is called the load stage.






## Usable platforms and applications
If you are doing web development or building web services, and you have a small team and budget, the tools listed below will let you learn open-source tools in the most cost-effective way, without having to foresee everything yourself. I have listed products I have used before and can recommend for your customers and your team.
### Customer/User support
By using the open-source software RustDesk and setting up its infrastructure on your VPS, you can use it without limits as an alternative to software like AnyDesk or TeamViewer.
1. https://rustdesk.com/
### Business/Project management
For project management, instead of tools like Jira you can use Taiga, either installed on your own VPS or through taiga.io.
1. https://taiga.io/

### Web services and proxies
#### Reverse proxy for web services
If you are not going to handle millions of requests at once (you probably won't), Caddy is a very good option because:
1. It sets up SSL automatically (certbot-style, out of the box).
2. Caddy has a much simpler configuration structure.
3. It supports HTTP/2 and HTTP/3, and in Caddy HTTP/3 support comes enabled by default.

https://caddyserver.com/

#### Proxy
If you want to set up a password-protected proxy instead of a private VPN and you need a simple setup, Squid proxy is just right for you: it doesn't get stuck on TLS and it doesn't cause headaches during installation. (For example, mitmproxy gets stuck on TLS.)

https://www.squid-cache.org/

### Version control system
If your team is inexperienced or you don't want to spend effort on version control systems, opening an organization on GitHub is the healthier choice. In addition, you can manage your process more easily with GitHub workflows and integrations.



#### A few recommendations
1. On GitHub, you can use Dependabot to automatically update packages and check for known vulnerabilities for free.

2. By installing Opencode, you can manage rules and issues for free.

### API/endpoint documentation
Regardless of platform, definitely use a Swagger plugin. You'll thank me later (note: don't forget to disable it when going to production).


### Mail system
If you want to set up a mail system for your customers, or deploy a mail service on your own server, and you have mail administration experience, let us point you to mailcow.
1.  https://mailcow.email/



 ### Monitoring system
If your server-side resources are scarce, use Beszel; if you have plenty of resources, you can use Zabbix.
You can easily install your agents on both bare metal and Docker. At the end of the day, you can observe your resources and trigger the alert system when something goes wrong on your servers.

1. https://beszel.dev/guide/hub-installation

#### Application monitoring & Tracing
##### Tracing
Here we can see which stage each request goes through and how long it takes.
https://github.com/jaegertracing/jaeger-ui
### Load balance & Cache


###  Testing systems

<img src="images/tr_images/apitesting.jpeg">

Of course, I know that writing tests and/or spending time on them during development is quite annoying. If you want to be lazy about testing, at least use the Google Lighthouse extension. (It will report the essential criteria and your shortcomings in a web application at a basic level.)

1. https://chromewebstore.google.com/detail/lighthouse/blipmdconlkpinefehnmjammfjpmpbjk
2. https://validator.w3.org/ (for HTML tests) definitely use it.
3. You can write unit tests with the test framework of the language/program you use.

#### CPU & Memory Flame Graphs
For CPU and memory flame graphs, what you need to do is find the library for that language.

####    Load testing
Use this package and you can easily test the load side.


https://www.npmjs.com/package/autocannon
### Load calculation
#### (Little's Law — Capacity formula — how many workers you need)
<code>
L = λ × W</code>

L = average number of requests in the system  |  λ = arrival rate (req/s)  |  W = average time in the system (s)

Example: 10 req/s arrive and each job takes 0.5 s → on average there are 5 requests in the system.

Worker capacity = worker_count / processing_time_s. If RPS exceeds this, the queue grows.



 ### Security
This is where things change color quite a bit. It is a field where investment is never enough and most institutions or people can't keep up, but I can give a few simple and effective recommendations.

    1. Always keep backups.
    2. Set up a firewall (ufw).
    3. Configure Cloudflare (the free tier is enough for startups).
    4. Build manageable systems with tools that are as small as possible. Avoid complex structures.
    5. Keep the libraries and infrastructure you use up to date.
    6. Install fail2ban.
    7. Apply Dependabot updates.
    8. Put API keys and similar information (secrets) in the environment.

Beyond this point, it's the security team's (blue team's) job anyway.


 ### Diagrams and planning systems
You can use Draw.io to draw C4 model and/or UML diagrams for planning.

1. https://www.drawio.com/

 ### IoT & Electronics needs
If you are new to electronics and you have sensor-related needs, use an ESP32; if you need an electronic device with an operating system, you can use a Raspberry Pi. They are suitable for beginners in terms of cost and ease of use.

If you have an IoT device with an operating system and you experience disconnections over SSH, you can open a port on your modem and manage your Linux-based device with Cockpit.

1. Cockpit
https://cockpit-project.org/


## Legal proceedings
https://medium.com/@dbsirmax/bili%C5%9Fimciler-i%CC%87%C3%A7in-hukuk-4fcfb33701f9

# References
    1. https://newsletter.pragmaticengineer.com/p/thriving-as-a-founding-engineer
    2. https://hypernestlabs.com/guides/hiring-founding-engineers-guide
    3. https://40226375.fs1.hubspotusercontent-na1.net/hubfs/40226375/Founding%20Engineer%20Guide.pdf
    4. https://www.getclera.com/blog/the-complete-interview-guide-for-founding-engineers-at-ai-startups
    5. https://www.quora.com/What-does-it-mean-to-be-a-founding-engineer
    6. https://www.paraform.com/blog/what-is-a-founding-engineer
    7. https://userjot.com/blog/caddy-reverse-proxy-nginx-alternative

    8. https://rihab-feki.medium.com/building-a-modern-data-warehouse-from-scratch-d18d346a7118

    9. https://www.linkedin.com/pulse/ihtiya%C3%A7-analizi-kim-i%C3%A7in-ne-%C3%BCretmeli-fatih-candan-5kobf/

    10.https://bytebytego.com/guides/the-ultimate-software-architect-knowledge-map/

    11.https://blog.levelupcoding.com/p/system-design-handbook-architecture

    12. Generative Engine Optimization (GEO) and Answer Engine Optimization (AEO)  https://www.youtube.com/watch?v=ubK0TX-_P40
