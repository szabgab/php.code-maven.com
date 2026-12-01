---
title: "Building WordPress Plugins with AI: Spec-Driven Development with PHP and Kiro"
timestamp: 2026-12-01T10:30:01
author: szabgab
published: true
description:
tags:
---

* [Code Maven live](https://live.code-maven.com/)
* [AI Maven on LinkedIn](https://www.linkedin.com/showcase/ai-code-maven/posts/?viewAsMember=true)
* [PHP Maven on LinkedIn](https://www.linkedin.com/showcase/php-maven/posts/?viewAsMember=true)


AI can generate PHP code in seconds, but generating code is not the same as engineering a reliable WordPress plugin.

In this talk, we explore how Spec-Driven Development (SDD) changes the way WordPress plugins can be developed with AI. Using Kiro IDE, we will move beyond ad-hoc prompting and define what our plugin should do before asking AI to implement it.

Starting with an idea for a WordPress plugin, we will transform it into structured requirements, technical design, and implementation tasks. We will then use Kiro's AI capabilities to implement the plugin step by step in PHP while respecting WordPress architecture, hooks, security requirements, coding conventions, and maintainability.

The session includes a practical demonstration showing the complete journey from an initial idea to a working WordPress plugin.

## Bio

[Haim Michael](https://www.linkedin.com/in/lifemichael/) is the Founder and CEO of [Zindell Technologies](https://zindell.com/), where he leads the development of several technology ventures, including [zindrex.com](https://zindrex.com/), [ngager.pro](https://ngager.pro/), and [prompo.ai](https://prompo.ai/).

With more than 20 years of experience in software development, architecture, and artificial intelligence, he helps organizations adopt modern, specification-driven approaches to building reliable and scalable systems.

Haim also provides professional training and strategic guidance to technology companies and has lectured at Bar-Ilan University, Ben-Gurion University, Reichman University, HIT, and the Technion.

{% youtube id="2YP2EmHdpT8" file="2026-11-30-Building-WordPress-Plugins-with-AI-Spec-Driven-Development-with-PHP-and-Kiro-Haim-Michael.mp4" %}

## Links

* [Haim Michael](https://www.linkedin.com/in/lifemichael/)
* [Zindell Technologies](https://zindell.com/)
* [Zindrex](https://zindrex.com)
* [ngager.pro](https://ngager.pro/)
* [prompo.ai](https://prompo.ai/)
* [XtremeJ](https://xtremej.dev/)
* [XtremePython](https://xtremepython.dev/)
* [XtremeAI](https://xtremeai.dev/)
* [XtremeJS](https://xtremejs.dev/)
* [YouTube](https://www.youtube.com/lifemichael)
* [Life Michael on Meetup](https://www.meetup.com/lifemichael/)
* [Life Michael in Hebrew on Meetup](https://www.meetup.com/lifemichaelisrael/)
* [Kiro](https://kiro.dev/)
* Spec-Kit / BMAD
* OpenSpec
* Intent
* Claude Code
* Cursor
* [Mermaid diagrams](https://mermaid.js.org/)
* [EARS - Easy Approach to Requirements Syntax](https://en.wikipedia.org/wiki/Easy_Approach_to_Requirements_Syntax)
* [WordPerss.org](https://wordpress.org/)
* [Blog of Life Michael](https://blog.lifemichael.com/)
* [Blog post about this event](https://lifemichael.com/en/building-wordpress-plugins-with-ai-at-php-maven/)


## Timestamps

* 00:00 Introduction by Gabor Szabo
* 01:22 Introduction by Haim Michael
* 05:40 The English Programming Language
* 06:58 The End of Code First Development
* 08:54 The Prompt Driven Development
* 09:47 Spec-Driven Development
* 11:08 Specs as the Missing Layer
* 11:44 Spec-Driven Development AI Tools (table)
* 13:20 The Kiro IDE
* 13:57 The Kiro Tools Family (IDE, CLI, Mobile, Web, Crew)
* 14:50 The Development Process
* 16:17 Seeing the Kiro IDE for the first time.
* 24:11 Pick the model you'd like to use.
* 25:44 AI Agents Hooks
* 26:37 Subagents
* 27:05 Tasks in Parallel
* 28:02 Kira Workflows
* 30:20 Cloud Based AI Agents
* 30:59 Continuous Orchestration
* 31:10 WordPress Plugins
* 34:59 The Plugin Directory Structure
* 37:20 Further Resources (links)
* 37:27 WordPress MCP Server
* 41:21 Best Practices
* 44:00 Takeaways
* 44:43 Q&A
* 45:30 Q: Link to the slides
* 46:42 Q: How much of the md files do you write yourself and how much does the AI write for you?
* 49:15 Q: How much of the documents is related to the code itself? Do you instruct it how the code should look like?
* 52:42 Q: So basically this approach can be used without using Kiro IDE? Starting from creating documentation and specs and tasks for building and testing, and actually building it afterwards.
* 54:08 Q: The layout of the markdown files?


## Transcript


1
00:00:01.930 --> 00:00:17.220
Gabor Szabo: So, hi, and welcome to the Code Maven channel, if you're watching on YouTube, and definitely hi to everyone who is here in this session of the, I think, AI Maven or PHP Maven? PHP Maven. I always

2
00:00:17.220 --> 00:00:24.809
Gabor Szabo: I have several names for these, these sessions, and Hein, thank you for agreeing to give this presentation, thank you very much.

3
00:00:25.110 --> 00:00:25.640
haim michael: Thanks, everybody.

4
00:00:25.640 --> 00:00:45.609
Gabor Szabo: Thanks, everyone, who joined us here, and as we said, you have the privilege of asking questions. Those people who are watching this on YouTube, then you please just go and like the video and follow the channel, and you will find below the video, you're going to find a link to

5
00:00:45.930 --> 00:00:52.980
Gabor Szabo: Or future events, and also link to various things about this specific presentation.

6
00:00:52.980 --> 00:01:07.269
Gabor Szabo: a link to the profile of haim and notes about this presentation, so check that out as well. And my name is Gabor, so let me introduce myself. I organize these events.

7
00:01:07.270 --> 00:01:17.059
Gabor Szabo: I would be happy to see you at a future event, where you can ask your questions directly yourself.

8
00:01:17.160 --> 00:01:21.549
Gabor Szabo: Is that said, now it's your turn, Haim. The stage is yours.

9
00:01:21.550 --> 00:01:31.889
haim michael: Okay, great. So, thanks for having me, inviting me, and taking my suggestion to deliver this talk.

10
00:01:32.350 --> 00:01:39.359
haim michael: So let me share the desktop. So… I prepared the slides.

11
00:01:41.750 --> 00:01:44.600
haim michael: And I also…

12
00:01:50.670 --> 00:01:58.920
haim michael: Mmm… Okay, so these are the slides I prepared, and I also opened Kiro.

13
00:01:59.400 --> 00:02:02.179
haim michael: So, let's, start.

14
00:02:02.870 --> 00:02:10.200
haim michael: So, this meetup is about, building WordPress plugins.

15
00:02:11.160 --> 00:02:13.010
haim michael: With AI.

16
00:02:13.360 --> 00:02:17.240
haim michael: Following the spec-driven development approach.

17
00:02:17.850 --> 00:02:23.690
haim michael: Using an IDE known as Kirok, the Cure IDE.

18
00:02:23.840 --> 00:02:33.919
haim michael: No… Actually, it won't be just about, developing plugins for WordPress. I will talk specifically

19
00:02:34.600 --> 00:02:38.360
haim michael: About WordPress plugins, development.

20
00:02:38.430 --> 00:02:56.839
haim michael: using the approach I'm going to present, but I believe that the benefit from this meetup for you is by far more than just plugins for WordPress. Plugins for WordPress is nice, but you can do much more.

21
00:02:57.590 --> 00:02:59.060
haim michael: So…

22
00:02:59.570 --> 00:03:07.090
haim michael: Let's, start. So, my name is Chaim Michal, or you can call me Michael, as in many other countries.

23
00:03:07.380 --> 00:03:09.210
haim michael: I'm from Tel Aviv.

24
00:03:09.820 --> 00:03:12.710
haim michael: I'm into software development for many years.

25
00:03:13.730 --> 00:03:15.780
haim michael: Actually, since I was a kid.

26
00:03:15.910 --> 00:03:25.110
haim michael: But, turning it into a profession, well, that happened, I think 25, 30 years ago, something like that.

27
00:03:26.020 --> 00:03:40.999
haim michael: And, I'm a lecturer in the university. I teach advanced topics in computer science. I do it for, 25 years already. Before that, I was a lecturer for courses in microeconomics in the Open University.

28
00:03:41.980 --> 00:03:45.990
haim michael: I wrote, books, I developed courses.

29
00:03:46.940 --> 00:04:02.650
haim michael: I have those four online conferences I organize every year, and just send me a message, I will send you the details for getting the free pass. I also have a meetup group running for more than 10 years.

30
00:04:03.080 --> 00:04:10.699
haim michael: And, I build communities, lots of video clips on YouTube, lots of topics, programming languages.

31
00:04:10.840 --> 00:04:16.380
haim michael: And I'm also a Cura ambassador. I'm…

32
00:04:17.130 --> 00:04:34.179
haim michael: I know the team behind the Kiro ID from AWS. I'm also AWS Community Builder and Miraculous, but for this meetup, I think the fact that I'm familiar with the team behind Kiro,

33
00:04:34.260 --> 00:04:43.420
haim michael: might have some, advantage, because I know under NDA, the plans would be… Develop what is…

34
00:04:44.220 --> 00:04:51.259
haim michael: about to arrive, so I'm familiar with that, family of products pretty well.

35
00:04:51.380 --> 00:05:10.809
haim michael: But I also have a passion to build, and during the year 2001, 2008, I… well, actually, we in my company, we developed hundreds of games and applications for mobile telephones. It was during the era of J2ME, if you remember. But after that, in 2008, I chose to…

36
00:05:11.770 --> 00:05:15.950
haim michael: Return back to my true passion, which is learning and teaching.

37
00:05:16.680 --> 00:05:31.680
haim michael: AI came to our world, and a year ago, my passion to build returned. So, in my company, Zindel Technologies, we developed separate adventures. Each venture is kind of a separate company.

38
00:05:31.680 --> 00:05:40.430
haim michael: And when I said we, I meant me and the AI agents, and… well, that is another story. This is not a story for today.

39
00:05:40.970 --> 00:05:42.230
haim michael: So let's start.

40
00:05:42.710 --> 00:05:47.420
haim michael: Well, the change that takes place is,

41
00:05:48.270 --> 00:05:53.740
haim michael: Well, I find it difficult to pick the right words.

42
00:05:53.880 --> 00:06:03.700
haim michael: But the bottom line is that AI is by far more than just a tool, and the revolution is by far bigger than,

43
00:06:04.660 --> 00:06:07.689
haim michael: We… well, we can imagine we can…

44
00:06:08.580 --> 00:06:18.170
haim michael: Think about the future, but trust me, when it comes to programming, it is by far more than most developers are aware of.

45
00:06:18.410 --> 00:06:32.289
haim michael: And for start, the true programming language, is indeed English. When Jensen said 3 years ago that English will be the most popular programming language, I couldn't take it seriously.

46
00:06:32.410 --> 00:06:44.750
haim michael: But then, AI came to my world, and the models improved month after month. And indeed, when I develop systems, I write text in English

47
00:06:45.180 --> 00:06:52.100
haim michael: And… Well, going over the code itself, well… Hardly happens.

48
00:06:53.920 --> 00:06:55.320
haim michael: already happens.

49
00:06:56.260 --> 00:06:57.500
haim michael: And…

50
00:06:58.920 --> 00:07:05.840
haim michael: Writing the code is no longer the challenge, the bottleneck is going over the code, and if you ask me, even that.

51
00:07:06.260 --> 00:07:14.140
haim michael: is no longer the real challenge, because we can use AI agents for that as well. The real challenge is creativity.

52
00:07:15.340 --> 00:07:23.889
haim michael: Now, it's not that humans are no longer needed, it is just about… different problems. Well, you see.

53
00:07:24.330 --> 00:07:32.100
haim michael: Before I, we had a spoon, we could dig into the ground. Now we have bulldozers.

54
00:07:32.570 --> 00:07:35.900
haim michael: problems… Continue to exist.

55
00:07:36.550 --> 00:07:37.580
haim michael: But…

56
00:07:38.030 --> 00:07:44.589
haim michael: those are different problems. Writing code is no longer a problem. Now, it is difficult for me to say that.

57
00:07:45.300 --> 00:07:54.079
haim michael: But the feeling that programming languages are to become kind of assembly, well, this is the direction.

58
00:07:54.490 --> 00:08:00.200
haim michael: And there are cases where it is already… Kind of assembly.

59
00:08:00.660 --> 00:08:07.509
haim michael: And in the long run, well, I don't know the future, but this is where it goes.

60
00:08:07.980 --> 00:08:11.220
haim michael: And when dealing with, simple.

61
00:08:11.810 --> 00:08:16.830
haim michael: software applications, such as plugins for WordPress in most cases.

62
00:08:16.860 --> 00:08:36.409
haim michael: web applications with server-side front-end, that you… that people in organizations use. Not… I'm not talking about something with scale, worldwide web, large number of, users. This is another scenario, but in most cases.

63
00:08:36.510 --> 00:08:43.929
haim michael: You don't need to know… Coding itself. You need to know…

64
00:08:44.700 --> 00:08:48.859
haim michael: The technologies, the possibilities, and most of all.

65
00:08:49.250 --> 00:08:54.089
haim michael: you need to know English in order to describe what you want to do, to develop, so…

66
00:08:55.280 --> 00:09:13.470
haim michael: In the beginning, it was about having a good prompt. You could just write a good prompt, get something, and that's it. But the problem with a prompt is that, after a year, when… or two, when you want to fix bags or add features.

67
00:09:13.540 --> 00:09:32.329
haim michael: it might break. I mean, you can… you might succeed adding the new feature you were thinking about, but something else suddenly doesn't work, or you might fix a bug, and another bug pop-up is shown. So, there is a problem with working with prompts.

68
00:09:33.740 --> 00:09:39.590
haim michael: Now… A year and a half ago?

69
00:09:39.900 --> 00:09:45.839
haim michael: when I started to explore the possibilities, because I have the passion to build.

70
00:09:46.050 --> 00:09:54.930
haim michael: I came across, the concept of using specs, or you can say a methodology. It's not a new one, it…

71
00:09:55.040 --> 00:10:01.380
haim michael: It exists for 30, 40, 50 years, maybe, but no one

72
00:10:01.540 --> 00:10:11.089
haim michael: cared about writing specs. We got used to writing code and do it fast. No one wanted to put time in documents.

73
00:10:11.090 --> 00:10:22.670
haim michael: But now that coding is cheap, and the AI generates code, and if you use good models, and you do it properly, you get excellent code,

74
00:10:23.570 --> 00:10:35.160
haim michael: the challenge is no longer coding, as I said, and if you want to have, let's say, detailed text that describes the system.

75
00:10:35.850 --> 00:10:52.469
haim michael: So that, in the long run, if after a year or two you fix a bag, you won't, cause another bag, so you can easily add a new feature without breaking other parts of the system. You must have detailed document that describes the system.

76
00:10:52.730 --> 00:10:54.020
haim michael: with you.

77
00:10:54.160 --> 00:11:05.940
haim michael: throughout the life cycle of the system. Now, that detailed document, we can call it specs, and actually,

78
00:11:07.110 --> 00:11:08.620
haim michael: What is the stock?

79
00:11:09.560 --> 00:11:25.209
haim michael: specs become the layer that we humans and AI are aligned with. You update the specs, and AI generates the code accordingly, generates the test accordingly.

80
00:11:25.320 --> 00:11:35.470
haim michael: And, from now on, if you stick with the specs, and just change the specs, Everything else…

81
00:11:35.700 --> 00:11:45.689
haim michael: will be fine, in most cases. AI will update the code, AI will update the test, and so on. So, specs is the solution.

82
00:11:46.230 --> 00:11:51.659
haim michael: No… It was clear for me that I'm going to use specs in my…

83
00:11:52.180 --> 00:12:07.480
haim michael: new passion, or let's say… it's not a new, it's an old passion to build, but now that I can do it without the challenge of finding humans that know coding properly, because you don't need that, AI will do the coding.

84
00:12:07.560 --> 00:12:18.420
haim michael: I started looking for tools to use specs, so I started trying tools, and then I came across Kiro by AWS,

85
00:12:19.270 --> 00:12:22.840
haim michael: And… I can share that,

86
00:12:23.720 --> 00:12:37.359
haim michael: Well, it wasn't available public to everyone. I was on a waiting list, and then when I got it and started playing with it, I was awake for almost a week. Didn't sleep.

87
00:12:38.040 --> 00:12:45.629
haim michael: Because I finally saw a very structured way that can work in the long run.

88
00:12:45.750 --> 00:13:01.249
haim michael: You see, the challenge is the long run, not having a prompt and have something that works. That is not a problem. Everyone can go to Base44, Lavable, whatever, describe what you want, and you will get the software up and running. The challenge is the long run.

89
00:13:01.540 --> 00:13:07.969
haim michael: And then, I felt… I felt in love, what can I say? KiroID was…

90
00:13:08.620 --> 00:13:16.760
haim michael: the best compared with all other options, and this is also the case if you ask ChatGPT which AI tool is the best for spec-driven.

91
00:13:17.170 --> 00:13:36.960
haim michael: you will get the answer that Kiro is the tool. So, KiroID is actually VS Code, and you can download at quiro.dev the KiroID for free. There is a plan. I mean, there is the free plan, but you're not going to have lots of credits there.

92
00:13:37.050 --> 00:13:43.129
haim michael: And if you are familiar with VS Code, start using QRID, it's very simple, it's almost the same.

93
00:13:43.610 --> 00:13:56.499
haim michael: But it was… you see, it was built for another era, an era where, we developed our software using specs, using text in English.

94
00:13:57.160 --> 00:14:07.409
haim michael: Now, there is a family of products. There is the Cura ID, there is Kiro CLI, which is very similar to Cloud Code, there is Cura Mobile, so you can use your mobile to develop.

95
00:14:07.410 --> 00:14:20.419
haim michael: It's… it might be useful if you have AI agents on the cloud and you want to check out their status on your way back home from work. You can open Kira Mobile and see the status of those AI agents.

96
00:14:20.420 --> 00:14:35.189
haim michael: And you also have Kira Web, that allows you to just open a web browser and start using Kira and continue the development, and Kira Crew, which is a specific tool for, handling, orchestrating multiple agents, think about agents on the cloud.

97
00:14:35.190 --> 00:14:46.199
haim michael: or on various computers, and you want to know the status, you want to schedule, and things like that. So, another state for each AI agent, so Cure Crew is the answer.

98
00:14:47.350 --> 00:14:48.410
haim michael: Now…

99
00:14:49.400 --> 00:15:00.300
haim michael: Before talking about the development process, I'm just sharing with you, when I started playing with Kiro, I started experimenting, and…

100
00:15:00.460 --> 00:15:01.470
haim michael: Well…

101
00:15:01.680 --> 00:15:17.109
haim michael: You see that the magic is not the AI tool itself. The magic is the LLM you are using. So if you are using, let's say, the newest model by Cloud or OpenAI, the strong one, you get results, usually good results.

102
00:15:17.250 --> 00:15:33.479
haim michael: The question is only, how are you going to use that model? And for that, you need AI tools, so there are lots of AI tools out there. It doesn't have to be Kiro. But you see, if you're using Kiro, you have a very structured development process, starting with the steering documents.

103
00:15:33.600 --> 00:15:35.840
haim michael: That are actually…

104
00:15:35.930 --> 00:15:56.059
haim michael: business documents about the product that actually influence AI when it takes decisions about which code to write, and so on. Diagrams. And when it comes to diagrams, it would be best using mermaid diagrams, because this is a library in JavaScript, and you can describe a diagram using some text, simple text.

105
00:15:56.170 --> 00:16:05.020
haim michael: Which means that the AI model will get just that small text, you don't need to send an entire PDF with the diagram, which is a bit…

106
00:16:05.200 --> 00:16:22.039
haim michael: more expensive. Well, a few months ago, it was a problem for the LLM to understand, now it can easily understand, but still, mermaid diagram is the best option. And here is Kiro Open, and I've just opened a product I developed using,

107
00:16:22.160 --> 00:16:34.229
haim michael: Kiro, it is a plugin for WordPress that provides another layer of defense against hackers. Now, you can…

108
00:16:34.330 --> 00:16:38.259
haim michael: If you'll go to, let me put it in the chat.

109
00:16:38.440 --> 00:16:55.969
haim michael: you can see the venture I'm working on, where that plugin was developed, and there are a few more that were already developed, because… but I still haven't released, because the coding is not the problem, the problem is, subset creativity, and then, checking the results. But if you go to Zindrex.

110
00:16:58.350 --> 00:17:04.960
haim michael: dot com, there you will find the product press gate, which… sorry, press…

111
00:17:05.140 --> 00:17:12.330
haim michael: Gate. This is the right word. And… and this is the project of PressGate, and you can see… you see, if I…

112
00:17:12.800 --> 00:17:18.919
haim michael: I press this button, this icon, I can see the steering document.

113
00:17:19.290 --> 00:17:29.499
haim michael: For PressGate, and, and detailed documents, everything in text, the business aspects, the product…

114
00:17:29.500 --> 00:17:47.019
haim michael: few diagrams that explain the product, and those steering documents are actually part of the context. Now, you can control which file will be part of the context, which will be part of the context, only on specific cases. And when I talk about the context.

115
00:17:47.030 --> 00:17:53.449
haim michael: Just imagine that when AI agents are working on your product.

116
00:17:54.300 --> 00:18:17.389
haim michael: Every request that is coming out of KiroID to the LLM on the server, it's not just the simple text asking for writing code to do something. Together with that text, the entire context, all of those steering documents are sent as well. They are part of the context. And they are part of the context through the entire

117
00:18:17.390 --> 00:18:28.319
haim michael: life of the project, so it is important to make an effort and have proper steering documents. And then you have the specs, and specs with Kiro is about

118
00:18:28.320 --> 00:18:49.510
haim michael: three parts. You see, and it's not… doesn't have to be just one spec. I mean, I started with the spec press gate, and then I decided that I also want the plugin to add a requirement from the domain when he enters WordPress, also to use Google Authenticator, you know?

119
00:18:49.510 --> 00:18:53.740
haim michael: It was very simple, I just… I've just asked for that.

120
00:18:53.990 --> 00:19:11.869
haim michael: and explain what… how exactly I want it to be. So I have the original specification, and then there is another specification for that specific, use of Google Authenticator. Now, if you go to any of them, you will see that every specification has three parts, requirements.

121
00:19:12.510 --> 00:19:22.310
haim michael: detailed description of the spec in a syntax known as EARS, EARS. You see, the syntax is very clear.

122
00:19:22.390 --> 00:19:40.030
haim michael: When two successors logins for the same user account originate from geographically different IP address within time, blah blah blah, the login monitor shall classify the event as an impassable travel anomaly. So, you have lots of requirements, and then the second phase…

123
00:19:40.440 --> 00:19:49.919
haim michael: And by the way, you can also include diagrams, mermaid diagrams, to explain what you want, and then you have the design. And the design is a detailed text

124
00:19:49.980 --> 00:20:00.970
haim michael: That describes the technology stack, the architecture, specific. Also, you can use mermaidiagrams. Now, you can watch the mermaidiagram. Here, you can see that.

125
00:20:01.560 --> 00:20:03.610
haim michael: It looks, pretty well.

126
00:20:03.880 --> 00:20:07.119
haim michael: You can zoom in, of course, and, and…

127
00:20:07.810 --> 00:20:18.100
haim michael: once you have the design, and you're fine with the design… and by the way, you don't need to type this text by yourself. You see, you have a chatbot.

128
00:20:18.530 --> 00:20:28.910
haim michael: and you ask the chatbot to do it for you. So, usually when I start a new project, I first go to another AIA, ask for a detailed prompt.

129
00:20:28.980 --> 00:20:41.730
haim michael: for developing something very specific, and then I give that prompt to Kiro and asked to create the steering documents. And then I go over the steering documents. If I want to introduce changes, I ask.

130
00:20:42.080 --> 00:20:44.750
haim michael: Kira, to introduce those changes.

131
00:20:45.110 --> 00:20:55.700
haim michael: And only when I'm fine, I move forward to the specs, and then the same with requirements. I ask AI to create the requirements, I ask AI to introduce changes.

132
00:20:55.850 --> 00:21:15.819
haim michael: And when I'm okay with the requirements, I move forward to the design, the second part of the specs. And the same happens again. I ask AI to create a design, to introduce changes, and now pay attention to the real magic. The third part of that specs is a list of tasks.

133
00:21:18.140 --> 00:21:23.100
haim michael: Word, just a moment… Iries,

134
00:21:24.060 --> 00:21:42.539
haim michael: A list of tasks, you see? Now, the idea is that AI will go over those tasks, perform them one by one, and when it completes, we have the product ready, we can move forward, we can check it, check the plugin we developed, and install it, and see that it works. Now, if something doesn't work.

135
00:21:42.650 --> 00:22:01.310
haim michael: I can return back and tell AI, look, that doesn't work exactly, and it will look for the bag, will suggest how to fix it, and so on. Now, this list of tasks is not just about tasks that, writing the code of the product, it is also tasks that are actually tests.

136
00:22:02.430 --> 00:22:11.489
haim michael: So, it is not just about, having Kiro writing the code, it's also about having Kiro writing the tests.

137
00:22:11.500 --> 00:22:28.330
haim michael: So it goes together, so we are, let's say, there are most likely that we are in the right direction. Now, that doesn't come instead of separated tests, I believe, that should be implemented, but at least for start, I can…

138
00:22:28.440 --> 00:22:41.890
haim michael: In specific cases, that is… this is fine. And of course, I can instruct having specific type of tests, and they will be generated. Now, look about how beautiful it is. When you look at a specific task.

139
00:22:42.040 --> 00:22:47.409
haim michael: You see the requirement, the exact requirements over here. Remember the requirements?

140
00:22:47.700 --> 00:22:49.300
haim michael: This is,

141
00:22:49.440 --> 00:23:05.080
haim michael: in the EARS syntax. So, every task, you know exactly which requirement it maps to. So everything is, is, structured in a very, precise way.

142
00:23:05.080 --> 00:23:16.319
haim michael: So, the place for error? Well, all error can happen, but it's very small. You can't compare it to other AI tools I know out there.

143
00:23:16.390 --> 00:23:19.990
haim michael: Now, yeah, these are markdown files.

144
00:23:24.320 --> 00:23:31.380
haim michael: the layout of the file. Well, you can open a file and you'll see that this is how it looks like.

145
00:23:31.740 --> 00:23:35.960
haim michael: And, of course, the LLM wrote them for me.

146
00:23:36.930 --> 00:23:49.970
haim michael: Now, back to the slide. So, this is the flow, and eventually we have a product we can move forward with. Now, as I said, I started experimenting, experimenting, and I found that

147
00:23:50.090 --> 00:23:53.660
haim michael: It works great with many platforms.

148
00:23:53.790 --> 00:24:13.160
haim michael: that Kiro team is not aware of, because the magic is not, the Kiro IDE. The magic is thanks to the LLM, that it was trained on huge amount of data, and I'm talking about the best LLM. Now, something very nice with Kiro.

149
00:24:13.350 --> 00:24:14.780
haim michael: You can pick.

150
00:24:15.350 --> 00:24:27.660
haim michael: over here, which LLM you want to use. Now, you can stay with the auto mode, and in that case, Kiro will pick the LLM according to the task.

151
00:24:27.810 --> 00:24:40.720
haim michael: But, let's say that you are now doing your first steps, and you just want to see how QR works. So, the free plan has a limited, I think, 550 credits?

152
00:24:41.370 --> 00:24:48.790
haim michael: But then you can pick, for instance, a very cheap model just to playing… to play with Kiro to see how it works.

153
00:24:49.090 --> 00:24:54.900
haim michael: Well, in terms of costs, I can share that,

154
00:24:55.630 --> 00:25:06.109
haim michael: I don't have huge costs when developing those various, ventures. I'm… I have a budget of,

155
00:25:06.240 --> 00:25:10.339
haim michael: of the $40, I think, Kira Pro per month.

156
00:25:10.560 --> 00:25:29.050
haim michael: And, it's not, drama, as you might heard, when developers using models and the budget is huge. I'm not there. I don't have those problems, I can share with you that.

157
00:25:29.180 --> 00:25:38.050
haim michael: And, let's move forward. So, there are lots of things you can do with Kiro beyond this,

158
00:25:38.260 --> 00:25:39.620
haim michael: flow…

159
00:25:39.850 --> 00:25:54.010
haim michael: spec-driven flow I've just explained. For instance, you can define hooks. A hook is a situation in which you want something to happen. For instance, you can define that whenever a new

160
00:25:54.220 --> 00:26:02.099
haim michael: Function is added, documentation will be auto… will be written, or a specific test will take place, or specific static analysis tool.

161
00:26:02.490 --> 00:26:18.979
haim michael: And it is very simple to define hooks. You just open the chat bot you have on the right, on the bottom, and describe what you want, and it will… and Cura will create that hook. Well, you can also go to the wizard.

162
00:26:19.190 --> 00:26:28.040
haim michael: But I found that eventually, those wizards, they belong to the old world. It is simpler to talk with the chat and tell the chat

163
00:26:28.140 --> 00:26:46.230
haim michael: the AI inside Kiro, what you want, and that AI inside Kiro will do it for you. So, defining hooks is very simple. Also, the same with creating sub-agents for doing review, or I don't know what, whatever you have in mind. You can create sub-agents.

164
00:26:46.700 --> 00:26:49.120
haim michael: just by describing…

165
00:26:49.430 --> 00:27:01.339
haim michael: The sub-agents you want, I want a sub-agent for doing refactoring, I want a sub-agent to do a security review, and so on, and you can have multiple sub-agents doing work for you.

166
00:27:02.520 --> 00:27:14.450
haim michael: Let's talk about those tasks in the list of tasks. Well, in the past, those tasks were performed… were completed one by one.

167
00:27:14.570 --> 00:27:21.719
haim michael: So developing, software using QRID could take, well, several days.

168
00:27:21.880 --> 00:27:29.170
haim michael: Now, what happens is that those tasks are split into waves.

169
00:27:29.430 --> 00:27:36.959
haim michael: and those waves are executed in parallel. So, today, this is my experience.

170
00:27:37.590 --> 00:27:42.180
haim michael: When asking to perform those tasks.

171
00:27:42.620 --> 00:27:48.519
haim michael: They're not performed one by one. There are several,

172
00:27:49.080 --> 00:28:01.880
haim michael: waves, and each wave is completed concurrently with the other. So… the entire system is developed faster, by far, compared with what it used to be in the beginning, a year ago.

173
00:28:01.960 --> 00:28:05.730
haim michael: Now, we have Cura workflows. You can…

174
00:28:05.730 --> 00:28:28.620
haim michael: describe a specific workflow, you can do it using JSON, for instance, it can look like this, and that workflow can be, AI agent will do a review, another agent using another LLM will also do the review on the same code, and then there is a third agent that will take the results and do something with it, generate a report or something.

175
00:28:28.630 --> 00:28:39.550
haim michael: So, every bureaucracy, you can… and give it to AI, and if you just know the possibilities.

176
00:28:39.680 --> 00:28:53.019
haim michael: everything becomes simpler. Just as with using Cloud Desktop, if you are familiar with Cloud Desktop, or the equivalent by, ChatGPT, lots of tasks I…

177
00:28:53.150 --> 00:29:12.699
haim michael: For instance, I had to send an email to each one of my students to send them, something very specific. I asked Claude to do the work, and he has access to my Google Drive, my computer, and it works excellent. Or, for instance, I have WordPress website.

178
00:29:13.480 --> 00:29:32.019
haim michael: I hardly go by myself to the admin page. I maintain those websites using Clode. Clode does for me everything. Last Saturday, someone gave me feedback that a specific website looks a bit old. I asked Claude.

179
00:29:32.210 --> 00:29:44.230
haim michael: to access that website as if it was me and do the work, so… but this is another story, this is not a story for today. But when working with AI and developing software.

180
00:29:44.310 --> 00:29:57.750
haim michael: We no longer code, we don't write code, we oddly look at the code, and if you still look at the code, well, there are cases where it might make sense, but those cases are very, very rare.

181
00:29:57.970 --> 00:30:15.449
haim michael: And back to the workflow concept, a simple JSON that describes such a scenario of having several agents doing review or something else, and then when they complete another agent, take the results, you do something with them,

182
00:30:16.140 --> 00:30:20.489
haim michael: It's very simple to achieve that, when using QROID.

183
00:30:21.010 --> 00:30:26.499
haim michael: Now, having AI agents in the cloud, if you have software systems.

184
00:30:26.560 --> 00:30:44.660
haim michael: that part of them are running in the cloud, then you might want to have AI agents over there doing stuff for you. That might be very useful for many cases. And with Kira, it's very simple to have that, whether Kira ID or another Kira, it's very simple.

185
00:30:44.660 --> 00:30:53.830
haim michael: And then you can use send agents to go over log messages, introduce small changes, small tests, monitoring, lots of things.

186
00:30:55.030 --> 00:31:07.840
haim michael: Now, when it comes to continuous orchestrations of a big number of agents, then you might want to use Key or Crew, as I said before. And now let's talk a bit

187
00:31:08.080 --> 00:31:12.300
haim michael: more about WordPress plugins, because this meetup

188
00:31:12.400 --> 00:31:26.840
haim michael: is for WordPress plugins, but remember, everything I show to you can be relevant for anything you have in mind. I can share with you, I did so many experiments. I developed apps for my Apple Watch.

189
00:31:26.980 --> 00:31:32.880
haim michael: I develop apps and games on my iOS devices. Even though you need Xcode.

190
00:31:33.450 --> 00:31:44.519
haim michael: Still, Kiro can generate the entire code, and then you just copy the folder to Xcode, and Xcode will execute the code, and it works great.

191
00:31:45.340 --> 00:31:53.279
haim michael: Because remember, the magic The true magic is thanks to the LLM on the server, the strong one.

192
00:31:53.570 --> 00:31:55.520
haim michael: Kiro is just a tool.

193
00:31:56.050 --> 00:32:00.919
haim michael: Now let's talk about WordPress plugins, because I found that you can easily develop plugins.

194
00:32:01.630 --> 00:32:03.849
haim michael: as PressGate, for instance.

195
00:32:04.040 --> 00:32:05.390
haim michael: And you know what?

196
00:32:06.300 --> 00:32:12.350
haim michael: I teach how to develop plugins for WordPress,

197
00:32:13.420 --> 00:32:16.750
haim michael: 20 years ago? 12 years ago?

198
00:32:17.210 --> 00:32:28.160
haim michael: 12, 13, 14 years ago, when I delivered, courses in PHP. I'm also a Zen-certified PHP engineer, so I teach how to develop plugins.

199
00:32:29.320 --> 00:32:37.290
haim michael: And, you know, in the morning, today, when I was thinking about this upcoming talk, Well, actually…

200
00:32:38.470 --> 00:32:39.890
haim michael: You don't need…

201
00:32:40.920 --> 00:32:52.640
haim michael: to know that much about how exactly a plugin works. You just need to know what you want to develop, because eventually you describe everything you want to develop in English.

202
00:32:53.450 --> 00:32:58.329
haim michael: But still, I thought to myself, okay, let's still put some slides about

203
00:32:58.690 --> 00:33:10.800
haim michael: specifically for WordPress plugins. So, you know WordPress, I assume? And WordPress plugin is a bunch of code, PHP, for the server side, and for the client, JavaScript, CSS, and so on.

204
00:33:11.280 --> 00:33:17.920
haim michael: And… you can develop a plugin, well, you can use Notepad if you want, but

205
00:33:18.190 --> 00:33:24.309
haim michael: The best practice is probably having a local installation, so you can easily test.

206
00:33:25.610 --> 00:33:32.050
haim michael: But, sharing with you my experience developing plugins, and I've developed several plugins during the last month.

207
00:33:32.420 --> 00:33:37.129
haim michael: I don't really do it, because if there is something that doesn't work.

208
00:33:37.820 --> 00:33:40.220
haim michael: I asked AI to fix that.

209
00:33:40.330 --> 00:33:50.350
haim michael: And so far, everything that didn't work properly, AI succeeded to find out the exact reason and fix.

210
00:33:51.570 --> 00:33:54.410
haim michael: I didn't find myself, even once.

211
00:33:54.590 --> 00:34:02.930
haim michael: looking at the code when it came to… well, maybe one just from out of curiosity, when dealing with plugins for WordPress.

212
00:34:03.550 --> 00:34:10.819
haim michael: at least those I develop. Maybe if I was developing a replica for Elementor.

213
00:34:10.969 --> 00:34:25.590
haim michael: maybe it was a… maybe it would have been a different story, but those plugins… and most plugins, actually, are not, visual editor such as Elementor, just… but if you want to develop Elementor, I think

214
00:34:25.710 --> 00:34:45.090
haim michael: that will work as well, without a big problem. Because, you see, Kiro executes everything by itself in a local environment, and go over the code very fast, and understand where it fails, and suggest how to fix, and usually I say, okay, I fix it, and usually it is indeed fixed.

215
00:34:45.280 --> 00:34:47.509
haim michael: Because, you see, the LLM,

216
00:34:48.530 --> 00:34:58.199
haim michael: We have today are so strong, and they get stronger and stronger, so it's, it's not what it used to be a year ago.

217
00:34:59.450 --> 00:35:13.410
haim michael: But still, a plugin is a plugin, so knowing a bit about the structure might help. Knowing about the header, that actually this is where WordPress fetch out the text, the data, and show it

218
00:35:13.410 --> 00:35:26.190
haim michael: in the… you know, when you have WordPress installation, there is a panel where you can see all the… there is a page with the details of all plugins. So, this is where the data…

219
00:35:26.440 --> 00:35:32.810
haim michael: it goes… this is from where WordPress, fetched the data in order to show, but…

220
00:35:33.240 --> 00:35:37.860
haim michael: again, as I said, if something doesn't look as it should.

221
00:35:38.210 --> 00:35:44.070
haim michael: you just tell Kira, the AI chatbot, please fix it, and it fixed.

222
00:35:44.440 --> 00:35:49.649
haim michael: So, even if you don't know this small detail, that is not going to stop you.

223
00:35:50.900 --> 00:35:58.920
haim michael: And then you can… everything that I prepared, those slides, are actually redundant. I added them…

224
00:35:59.050 --> 00:36:04.209
haim michael: Because I was thinking maybe… Still, it's a meeting about…

225
00:36:04.340 --> 00:36:08.529
haim michael: plugin for WordPress, but actually, LLM, when it comes to this.

226
00:36:08.870 --> 00:36:28.390
haim michael: It works amazing, so you don't need to know… but still, if you want the concept of having a specific function to work at specific points, such as when the page is loaded, when the user logs in, this is those actions, or filtering data.

227
00:36:28.430 --> 00:36:43.379
haim michael: And the plugin has a lifecycle, there's the activation, there's the deactivation and uninstallation, so you can assign for each one of those, event-specific, things that will happen, and,

228
00:36:43.380 --> 00:36:51.670
haim michael: Usually, the LLM I was working with was thinking about so many things I haven't thought about that I can only thank.

229
00:36:51.760 --> 00:36:52.990
haim michael: To his…

230
00:36:53.140 --> 00:37:05.250
haim michael: wisdom. For instance, when someone uninstalls the breast gate, it is important to clean the database so that it won't be a problem to install it again.

231
00:37:06.140 --> 00:37:08.560
haim michael: Now…

232
00:37:08.780 --> 00:37:24.169
haim michael: there is… there are more than one way to access the database, and WordPress also has a REST API, just… maybe it's good to know, because maybe you have an idea that is based on using that REST API. So here is a list of resources. Now…

233
00:37:25.160 --> 00:37:27.319
haim michael: One thing very important.

234
00:37:27.340 --> 00:37:39.509
haim michael: when you work with AI, you should optimize it for your needs, not just when developing plugins for WordPress. It can be anything, and optimizing AI

235
00:37:39.510 --> 00:37:53.820
haim michael: The first thing to think about is connecting the IDE with the NCP server. MCP server is actually a server that provides data and tools, and

236
00:37:54.020 --> 00:38:08.449
haim michael: if you want to develop a plugin for WordPress, it would be best to use WordPress.org MCP Server. Now, when I developed PressGate, that MCP server, that didn't exist.

237
00:38:09.150 --> 00:38:21.130
haim michael: So, the plugins I developed afterwards, I was already using this MCP server. It's very simple to connect an MCP server to Kiro, so that the AI

238
00:38:21.340 --> 00:38:27.069
haim michael: that you use through Kiro will use that MCP server to get exact

239
00:38:27.070 --> 00:38:37.359
haim michael: information about how the plugin… what is the style guide that should… we should… it should follow, how the plugin should work, because there are very specific guidelines

240
00:38:37.360 --> 00:38:47.240
haim michael: that you must adhere, if you want afterwards, to submit the plugin to be included in the directory of WordPress.

241
00:38:47.910 --> 00:39:03.079
haim michael: Now, the process of submitting a plugin to that directory involves with some sort of a test that a human with AI is doing on the other end, and then it returns back with feedback.

242
00:39:03.120 --> 00:39:15.280
haim michael: So, we're going over that feedback, introducing the fixes. Maybe this is a moment where you need to know a bit more than just about describing in English the plugin you want to develop.

243
00:39:15.870 --> 00:39:27.730
haim michael: Anyway, that WordPress.org MCP server is highly important that you connect your Cure ID with, because otherwise AI won't be as good as it could be.

244
00:39:27.980 --> 00:39:31.160
haim michael: Now, connecting an MCP server is very simple.

245
00:39:31.850 --> 00:39:34.740
haim michael: You just need to update.

246
00:39:34.990 --> 00:39:37.460
haim michael: Over here, you have MCP servers.

247
00:39:37.490 --> 00:39:52.539
haim michael: And here's a file. Now, I'm not going to press this icon, because then what you will see is a text file that looks like this, but over here, there will also be the password I received from WordPress.

248
00:39:52.540 --> 00:40:04.789
haim michael: in order to connect and use their MCP server. There is a need to do some sort of authentication, authorization. Here is the link for all the information you need.

249
00:40:04.790 --> 00:40:20.049
haim michael: you can't just connect WordPress.org MCP server. It doesn't work like that. You need to go through a process where you use your credentials, username and password on WordPress.org.

250
00:40:20.050 --> 00:40:25.170
haim michael: And in that process, you eventually get a code that you need to put over here.

251
00:40:25.170 --> 00:40:32.039
haim michael: So, just follow the guidelines over here, and then you will have that WordPress MCP server up and running.

252
00:40:32.440 --> 00:40:41.760
haim michael: Now, don't mix this MCP server with another MCP server that, exists in every WordPress installation. This is something else.

253
00:40:41.780 --> 00:40:46.979
haim michael: That actually… I don't use, because I prefer to use cloud working

254
00:40:46.980 --> 00:41:09.609
haim michael: directly with the web browser, after installing in that web browser an extension for Cloud that, allows Cloud easily using the MCP server that exists in every web browser, so that Cloud will work with my WordPress installation if it was a human. This is my preferred way of working.

255
00:41:09.610 --> 00:41:14.680
haim michael: But here, I'm not talking about… again, this is the MCP server for developing plugins.

256
00:41:14.680 --> 00:41:20.749
haim michael: And this is the link, follow that link, and make sure you install that NCP server.

257
00:41:21.480 --> 00:41:23.470
haim michael: Now, best practices.

258
00:41:23.640 --> 00:41:41.189
haim michael: work with the specs. Update the specs. Whether you develop a plugin for WordPress or something else, don't go to the code directly. Ask AI to fix the spec, and then the reaction will be an update to the code and the tests. Work this way.

259
00:41:41.610 --> 00:41:46.970
haim michael: Detailed steering documents will ensure that AI will get better decisions.

260
00:41:48.230 --> 00:42:00.129
haim michael: Pay attention to the technical design, because then, because otherwise, if you develop something and then you want to introduce changes, it is possible, but there is a price, you need to pay

261
00:42:00.270 --> 00:42:07.690
haim michael: For the tokens, And it might be expensive, because AI will need to go over what you already did.

262
00:42:08.070 --> 00:42:09.629
haim michael: Try to avoid that.

263
00:42:09.830 --> 00:42:16.330
haim michael: Now, AI optimization. It's not just about connecting the MCP server, as I have just demonstrated.

264
00:42:16.820 --> 00:42:18.350
haim michael: skills.

265
00:42:18.500 --> 00:42:21.159
haim michael: Well, developing a plugin for WordPress.

266
00:42:21.210 --> 00:42:30.180
haim michael: I didn't use any specific skill for that, but maybe there is a place to develop skills or find skills relevant that others develop.

267
00:42:30.230 --> 00:42:37.019
haim michael: For now, I think that the MCP server, provided by WordPress.org probably do the work.

268
00:42:37.030 --> 00:42:53.449
haim michael: But in general, when developing with Kiro, make sure to install the relevant skills so that the work will be better. And then, also, working with Kiro, they have something known as power. Power is a bundle of NCP tools, knowledge, and a few more things.

269
00:42:53.450 --> 00:42:59.500
haim michael: So, in some cases, you will find a power… a power you can install into Kiro.

270
00:42:59.500 --> 00:43:14.860
haim michael: For instance, working with Figma, you can install a power. A power is very similar to, you know, in Matrix, when you… Neil was lying down, and then they placed a needle in his mind, and after 2 seconds, he said, oh, I know Kung Fu, remember?

271
00:43:15.180 --> 00:43:20.740
haim michael: This is power, so you can power Kiro with multiple powers if they exist.

272
00:43:20.820 --> 00:43:39.889
haim michael: That will, eventually optimize the use of AI, because it won't be just what AI knows, it will be additional information coming from the power, and the same principle, MCP Server. But the power usually already includes MCP Server. But for WordPress plugins, I haven't seen the power, not yet.

273
00:43:40.430 --> 00:43:43.869
haim michael: Now, the right level of orchestration,

274
00:43:44.290 --> 00:44:02.050
haim michael: I don't think that you need to be in a hurry and use multiple AI agents, even though there is no need for that. Keep it simple, develop what you need. Don't be in a rush for multiple AI agents. There is a price you need to pay. Those tokens eventually might be expensive. Now, the takeaway.

275
00:44:02.650 --> 00:44:05.189
haim michael: Coding is cheap, sorry.

276
00:44:05.300 --> 00:44:07.829
haim michael: It used to be expensive, now it's cheap.

277
00:44:08.670 --> 00:44:14.540
haim michael: specs, coordinate the development. You can use Kiro, you can use other IDs, other tools.

278
00:44:14.720 --> 00:44:30.000
haim michael: But, in my opinion, Kiva IDs, for me, for people without any technical background, that want to start developer systems, I think your ID is the best. And also, this is the opinion, if you ask JGPT or Claude.

279
00:44:30.090 --> 00:44:43.660
haim michael: And eventually, we are moving to a higher level of abstraction. Yeah, it freaks me out as well. I don't know where it goes, but no doubt that coding itself no longer exists for humans, this is something for machines.

280
00:44:43.750 --> 00:45:02.580
haim michael: And that's it, and this is the QR code for my LinkedIn account. This is my blog. I will be very glad to be friends on LinkedIn. These are a newsletters I produce every month, and I told you about that in a meetup group I have, and the ventures, and that's it.

281
00:45:03.220 --> 00:45:09.279
haim michael: Okay, I'm… So I'm okay with the time, I hope.

282
00:45:10.270 --> 00:45:12.970
Gabor Szabo: Yeah, yeah, yeah, you were right on time.

283
00:45:13.100 --> 00:45:14.640
Gabor Szabo: Thank you very much.

284
00:45:16.100 --> 00:45:21.139
Gabor Szabo: If anyone has questions, please write them in the chat now. I have a few.

285
00:45:21.410 --> 00:45:26.899
Gabor Szabo: So in the meantime, I'm going to ask and let other people type in their questions.

286
00:45:28.620 --> 00:45:43.980
haim michael: Yeah, I see the slides. Well, you see blog.lashmachel.com? Every talk I deliver, eventually, I write a post in that blog, and also in that blog, if you look on top, there is a tab. Its name is, Talks.

287
00:45:43.980 --> 00:45:56.899
haim michael: where you can find all talks I deliver in conferences, meetups, and for each talk, there is usually a link for a video, link for the slides, and link for the post I wrote. So, everything goes public eventually.

288
00:45:56.900 --> 00:46:15.700
Gabor Szabo: Yeah, excellent. So I'm going to… I'll link to the place, I'll send you the link to the website, where eventually this will be hosted. Actually, it's on the live website. I'm sharing with everyone now.

289
00:46:17.230 --> 00:46:19.279
haim michael: And to stop sharing, maybe I stopped sharing.

290
00:46:19.280 --> 00:46:22.590
Gabor Szabo: No, no, no, no, no worry, I'll…

291
00:46:22.920 --> 00:46:30.820
Gabor Szabo: this… this is going to be the link below the video as well, that I just shared in the… in the… in the chat as well.

292
00:46:30.820 --> 00:46:45.150
Gabor Szabo: And I'm going to link from there to your blog, and there are already some links, so that will be there. Thank you. I wanted to ask all the specs and all these, which

293
00:46:45.200 --> 00:46:56.169
Gabor Szabo: which part do you write yourself? How much do you write yourself? How much you ask the LLM to write? How much you edit what the LLM wrote?

294
00:46:56.640 --> 00:47:00.820
haim michael: Okay, one by one, I don't write any specs by myself.

295
00:47:02.040 --> 00:47:04.800
haim michael: I ask AI to write after I give him

296
00:47:04.800 --> 00:47:28.410
haim michael: Well, I start with the steering documents. So, first, you create the steering documents. Now, I overview the steering documents. If something I don't like, I ask him to change. Then I move to the specs, and I tell him what the specs is about, because you can create other specs just for the first version, and another spec for the second version. And actually, you find yourself interact with the AI chatbot.

297
00:47:28.410 --> 00:47:37.650
haim michael: And you can… usually you… as a recommendation, you can tag it as a recommendation, you can avoid. I write nothing. If I want to change, I ask AI to change.

298
00:47:37.650 --> 00:47:49.069
haim michael: I read the specs, most of them, or not, I can't say… saying that I read all of them won't be correct. The code, I hardly look at.

299
00:47:49.100 --> 00:48:13.860
haim michael: I mean, maybe not at all, maybe a bit. Depends on the project. There are projects that I don't look at the code at all. I don't mind what the code is. And there are projects that I do look at the code, or at least I instruct to have a specific architecture in order to achieve specific performance, or a specific mechanism. In some cases where, when I have a

300
00:48:13.860 --> 00:48:14.830
haim michael: problem?

301
00:48:14.940 --> 00:48:30.910
haim michael: something doesn't work properly, then I need to delve into and think about possibilities, so I tell them exactly what I want… how I want it to be, and usually it's about, okay, you will use WebSockets, and if it fails, there will be an Ardocs connection.

302
00:48:31.140 --> 00:48:46.629
haim michael: this is what I tell him, and I say, Capiche, he said, Capiche, and that's it. He moves forward. This is very simple for you, for the AI to implement. You see, AI is kind of a bulldozer. It can do huge amount of work.

303
00:48:47.550 --> 00:48:52.030
haim michael: You just need to give the right instructions, and that's it, yeah.

304
00:48:52.030 --> 00:49:04.359
Gabor Szabo: So basically, if I understand correctly, you are talking to the AI, you're writing prompts, in order to write the document… the steering documents, and then the specification, and all of these things.

305
00:49:04.360 --> 00:49:04.790
haim michael: Yeah.

306
00:49:04.790 --> 00:49:05.220
Gabor Szabo: Exactly.

307
00:49:05.220 --> 00:49:10.420
haim michael: Exactly. I write… I don't talk, I write because I enjoy music, and then I write type.

308
00:49:10.420 --> 00:49:10.880
Gabor Szabo: Yeah.

309
00:49:10.880 --> 00:49:13.219
haim michael: I'm in the right mood, and it goes like that.

310
00:49:13.220 --> 00:49:17.370
Gabor Szabo: Okay, how much do you… right…

311
00:49:17.810 --> 00:49:29.789
Gabor Szabo: how much is in these documents, and what you talk… what you tell it, related to the… to the code itself? Meaning,

312
00:49:29.900 --> 00:49:44.480
Gabor Szabo: do you instruct it to write functions which are, I don't know, less than 20 lines long, or how to structure the code, or you don't get involved at all in how it writes the code?

313
00:49:44.480 --> 00:49:48.720
haim michael: Well, it depends. When it comes to WordPress plugins, I…

314
00:49:48.720 --> 00:50:05.620
haim michael: asking to follow WordPress guidelines, and there is the MCP server, so it will be, because there are requirements, if you want to submit the plugin to be included in their directory, you can… you need to follow specific rules. Well, when dealing with other projects.

315
00:50:05.620 --> 00:50:22.270
haim michael: I instruct the AI to follow specific style guide, and if it's web application, also specific security guidelines, and it usually does a very good job. Well.

316
00:50:22.510 --> 00:50:38.370
haim michael: Yeah, and you can actually instruct whatever you have in mind. If there is specific guidelines for writing code in Python you want Kiro to follow, it won't be a problem. You will just need to put it in the steering document, because this is something that

317
00:50:38.370 --> 00:50:50.630
haim michael: it should be part of the project throughout the life cycle. It isn't something for the specs, it is something for the steering documents, okay? The specs is… to be more specific, okay, this is…

318
00:50:50.630 --> 00:50:55.690
haim michael: authentication using Google Alpha and so on, for instance, things like that.

319
00:50:56.070 --> 00:51:08.129
haim michael: You can do everything you want, everything you have in mind, and if you have in mind specific style guides, specific… whatever you have in mind, PEP8 in Python, it will do a great job.

320
00:51:08.480 --> 00:51:12.720
haim michael: Look, AI is not perfect, Okay, it's not God.

321
00:51:12.910 --> 00:51:25.569
haim michael: Let's be a… be reason… let's go back to… let's be reasonable. It's not perfect, it's not God, but it is better than any other human I have known in my entire life, including me, when it comes to coding.

322
00:51:25.930 --> 00:51:38.850
haim michael: If you put it in the right direction, if you work with proper specs and tests, you see, with Kira, it works because that list of tasks is not just about tasks for writing code, it's also tasks that are tests.

323
00:51:39.420 --> 00:51:41.639
haim michael: Lots of different types of tests.

324
00:51:41.780 --> 00:51:43.460
haim michael: So it goes together.

325
00:51:43.620 --> 00:51:53.160
haim michael: I don't think that those tests are sufficient, because in some cases, I found AI go to a specific test and change it just to have it…

326
00:51:53.440 --> 00:52:04.260
haim michael: Just so that it passed, okay? So I still think that in some projects, you need another testing environment separated from Kiro.

327
00:52:04.370 --> 00:52:11.559
haim michael: But, for start, just to get the alpha version, those tests are great.

328
00:52:12.270 --> 00:52:30.980
haim michael: Anything you have in mind, you can… you just need to instruct and work, you know, in a structured way, as it happens with KiroID, and that ears, you know, the syntax in ears, I don't know ears, I mean, I know I can read, understand, but Kiro generates that text. I just go over…

329
00:52:30.980 --> 00:52:43.050
haim michael: Not everything, depends, some cases I don't, in some cases I do. Depends on the product, depends on how I do it. And, and, it works! What can I say? It works amazing.

330
00:52:43.340 --> 00:52:51.169
Gabor Szabo: We have another question… we have a question now from someone else. So, basically, this approach can be used without using Kiro IDE.

331
00:52:52.210 --> 00:53:00.490
Gabor Szabo: Starting from creating documentation and specs and tasks for building and testing, and actually building it afterwards.

332
00:53:00.810 --> 00:53:06.650
haim michael: Of course, Kira is just a tool, you can use any AI tool you want. But, you see.

333
00:53:07.340 --> 00:53:18.520
haim michael: there is, you know, Arness for the AI agents, so they will be in a… will do what they should do without doing things they shouldn't do. This is the meaning of earnest.

334
00:53:18.580 --> 00:53:29.369
haim michael: Kiro already includes Arnis. Kiro already includes the use of EARS, so that we don't have ambiguity. If you are using Cloud Code.

335
00:53:29.370 --> 00:53:38.649
haim michael: You need to have the same. You need to have EARS or something equivalent, so you have less ambiguity. You need to have honest, proper earnest.

336
00:53:38.820 --> 00:53:56.919
haim michael: So, I think it is simpler for most people to use QRID and not start building the entire development process as it happens when using cloud code. And again, the magic is thanks to the LLM on the server, the strong LLM, not a cheap one.

337
00:53:56.920 --> 00:53:58.920
haim michael: When you use a strong one.

338
00:53:58.920 --> 00:54:04.299
haim michael: The results are amazing, and they continuously improve every month. It's amazing.

339
00:54:05.260 --> 00:54:07.020
Gabor Szabo: Yeah, yeah.

340
00:54:07.340 --> 00:54:12.549
Gabor Szabo: Yeah. So, I also had this question,

341
00:54:12.660 --> 00:54:18.009
Gabor Szabo: that I would want… I would be happy to see the layout of the files, of the Markdown files.

342
00:54:18.010 --> 00:54:19.820
haim michael: Yeah, yeah, but… Let's… let's…

343
00:54:19.820 --> 00:54:23.739
Gabor Szabo: The various stages that you mentioned, if, if the…

344
00:54:23.910 --> 00:54:29.049
haim michael: Yeah, this is, the specific project of, PressGate, I think?

345
00:54:29.710 --> 00:54:40.990
haim michael: Yeah, this is PresGate, currently exists for WordPress only. I have a plan, maybe do it for Moodle as well. So let's take a look, for instance, coding standards.

346
00:54:41.270 --> 00:54:46.150
haim michael: Here it is. Let's close the chatbot.

347
00:54:46.260 --> 00:54:46.900
haim michael: Swing.

348
00:54:46.900 --> 00:55:01.589
Gabor Szabo: Running… can… could you run 3 on the… on the folder, in the folder, to see… so we can see where the… the markdown files are? How… the layout of the… well, this is the… what you can… what you can see now is the file structure

349
00:55:02.190 --> 00:55:06.289
Gabor Szabo: the file system of… with the PHP files.

350
00:55:06.290 --> 00:55:09.249
haim michael: Yeah, this is the structure of the platform.

351
00:55:09.570 --> 00:55:15.159
haim michael: itself is PressGate, and when you develop a plugin, there is a folder that it's named.

352
00:55:15.160 --> 00:55:20.980
Gabor Szabo: I would be interested in the Markdown files. The same thing, the tree of the markdown files.

353
00:55:22.660 --> 00:55:26.960
haim michael: And these are the marked down files that are the steering documents.

354
00:55:27.430 --> 00:55:31.679
haim michael: And then when you look at the requirements, this is also markdown 5. Everything is.

355
00:55:31.680 --> 00:55:35.810
Gabor Szabo: Yeah, yeah, I understand, but these are, like…

356
00:55:36.060 --> 00:55:39.410
Gabor Szabo: these are all stored in your Git repository, right?

357
00:55:39.410 --> 00:55:52.819
haim michael: No, no, no, no. When you work with KiroID, you actually have a folder which is the project, and inside that folder, there is a subfolder that its name is .kiro.

358
00:55:53.220 --> 00:55:58.140
haim michael: Now, if I look at the files themselves, you can see I have .kira.

359
00:55:58.180 --> 00:56:06.409
haim michael: This is where I have, definitions for the specs, the steering documents.

360
00:56:06.410 --> 00:56:19.770
haim michael: a definition of oaks, if I have some specific file for agents, this is all inside the .curo folder that is inside the folder, which is the project. So inside .

361
00:56:19.800 --> 00:56:26.669
haim michael: you have, lots of Markdown files organized in separated folders. For instance, specs.

362
00:56:26.700 --> 00:56:41.239
haim michael: as, we have two specs, the original specs for PressGate, and then there is another spec for the Google Authenticator. Each one of them is a folder, and then you have the design.md file.

363
00:56:41.260 --> 00:56:48.309
haim michael: Require… well, at first, it's the requirements in years, and then the design, and then the list of tasks.

364
00:56:49.740 --> 00:56:54.140
Gabor Szabo: Okay, so, but… so… so this is the Press Gate project?

365
00:56:54.270 --> 00:57:01.030
haim michael: Yeah, this is the PressGate project, which is available for free, and I have no intention to charge money for that.

366
00:57:01.360 --> 00:57:03.469
haim michael: Because coding is cheap. If I were to try.

367
00:57:03.470 --> 00:57:07.799
Gabor Szabo: But all this, all this is in your GitH repository, right? So the… No, no, no, no.

368
00:57:08.310 --> 00:57:12.910
haim michael: I don't publish my project on Git as a public report.

369
00:57:12.910 --> 00:57:17.350
Gabor Szabo: Not public, not public, but you keep it in a Git repository, no?

370
00:57:17.980 --> 00:57:32.839
haim michael: Actually, I was so… in a hurry to complete so fast that I even… and I do it, me and the AI agent, so I skipped the part of setting up a Git repository.

371
00:57:32.840 --> 00:57:47.340
haim michael: properly on my computer, because there are no other humans involved. So, in my case, I have everything on my computer, and it is backed… there is a backup to iCloud, everything.

372
00:57:47.360 --> 00:57:48.540
haim michael: Always.

373
00:57:48.590 --> 00:58:01.859
haim michael: and from iCloud to other computers I have, so I can move from one computer to another, so I'm not going to lose anything. But I don't track for now, after the changes in versions. I don't really do it.

374
00:58:01.890 --> 00:58:21.139
haim michael: You can do it, and you can integrate Kiro with GitHub to work fluently. You can also have the update automatically to the GitHub, and you can also have a deployment of the files directly to the cloud, so you just need to press a button and the deployment takes place.

375
00:58:21.340 --> 00:58:35.509
haim michael: In this project, because I work alone, I chose for the meantime not to set up a GitHub on my computer. I still have open questions, many open questions about those projects.

376
00:58:35.540 --> 00:58:41.559
haim michael: And, so this is something… it's in the to-do list, and it will wait.

377
00:58:42.290 --> 00:58:46.009
haim michael: AI tech decisions, but you can absolutely connect with GitHub.

378
00:58:46.160 --> 00:58:59.149
haim michael: And you… but I did pay the attention, and I have that GitHub ignore, because there are specific files that I do not want them to go to GitHub, such as, say, you know,

379
00:58:59.530 --> 00:59:00.810
haim michael: The 5…

380
00:59:00.810 --> 00:59:03.069
Gabor Szabo: Integration files, secrets, of course, yeah.

381
00:59:03.070 --> 00:59:04.920
haim michael: Yeah, all of that, yeah, exactly.

382
00:59:05.490 --> 00:59:06.060
Gabor Szabo: Yeah.

383
00:59:06.310 --> 00:59:09.299
Gabor Szabo: Excellent, excellent, yeah, thank you.

384
00:59:09.440 --> 00:59:12.999
Gabor Szabo: Any more questions in the, in the chat room?

385
00:59:18.700 --> 00:59:39.260
Gabor Szabo: If not, then I think we can thank you, and we can finish the video recording. I would like to remind everyone that if you stay… if you're interested, then you can stay after the… we stop the recording, and we can continue some conversation about this, or about anything else.

386
00:59:39.910 --> 00:59:43.360
Gabor Szabo: Probably related to programming.

387
00:59:43.530 --> 00:59:50.180
Gabor Szabo: And thanks, everyone, who were… so again, thanks, aim, for the presentation, and everyone who were here.

388
00:59:50.580 --> 01:00:03.629
Gabor Szabo: if you're people who are watching this on YouTube, reminder to like the video and follow the channel, and just a reminder that below the video, you will find links to

389
01:00:03.910 --> 01:00:22.729
Gabor Szabo: future events, and to, for example, to the slide… to the blogs of haim, and then to the slides, where he writes about this presentation. So, thank you very much for being here, and see you at one of our upcoming events. Bye-bye!

390
01:00:25.130 --> 01:00:26.000
haim michael: Okay.

