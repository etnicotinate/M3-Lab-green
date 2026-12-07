---
title: Team
nav:
  order: 2
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

Our team consists of members from Eastern Institute of Technology. Find out more about EIT [here](https://www.eitech.edu.cn/en/).

## Principal Investigator

{% include list_team.html
   data="members"
   component="portrait"
   filter="role == 'pi'"
%}

## Faculty

{% include list_team.html
   data="members"
   component="portrait"
   filter="role == 'faculty'"
%}

## Research Fellows

{% include list_team.html
   data="members"
   component="portrait"
   filter="role == 'postdoc'"
%}

## PhD Students

{% include list_team.html
   data="members"
   component="portrait"
   filter="role == 'phd'"
%}

## Master Students

{% include list_team.html
   data="members"
   component="portrait"
   filter="role == 'master'"
%}

## Undergrad Students

{% include list_team.html
   data="members"
   component="portrait"
   filter="role == 'undergrad'"
%}

## Visiting People

{% include list_team.html
   data="members"
   component="portrait"
   filter="role == 'visiting'"
%}

{% include section.html dark=true %}

We work with a wide range of outstanding groups from around the world, and we're always on the lookout for new and unique perspectives. We want to push the frontier of computatipnal materials science and AI for science, creating new breakthroughs in the field of all-solid-state batteries.

{% include button.html icon="fa-solid fa-handshake-angle" text="Join the Team" link="joinUs" style="button" %}

{% include section.html %}

## Alumni

{% include list_team.html
   data="members"
   component="portrait"
   style="small"
   filter="role == 'alumni'"
%}

{% include section.html background="images/background.bac.jpg" dark=true %}

## WE LIKE 2 PARTY (Gallery)

Our team thrives on collaboration across disciplines and institutions, bringing together innovative ideas and diverse perspectives to tackle the challenges of Multiscale Modeling and Machine Learning. Whether you’re interested in joining us or learning more about our research, we encourage you to explore the exciting work we’re doing.

{% include section.html %}

{% capture content %}

{% include figure.html image="team/photos/group/Yuyao_20261205.jpg" %}
{% include figure.html image="team/photos/group/group-dinner_2026-Jul.jpg" %}
{% include figure.html image="team/photos/group/teacher-day_2026.jpg" %}
{% include figure.html image="team/photos/group/group-dinner_2026-Sep.jpg" %}
{% include figure.html image="team/photos/Feilong_leave.jpg.jpg" %}

{% include figure.html image="team/photos/group/Niu-New_dinner.jpg" %}
{% include figure.html image="team/photos/group/teachers-day_2025.png" %}
{% include figure.html image="team/photos/group/group-meeting_2025.jpg" %}
{% include figure.html image="team/photos/group/group-eating.jpg" %}
{% include figure.html image="team/photos/group/EIT_MSE_platform1.jpg" %}
{% include figure.html image="team/photos/group/EIT_MSE_platform2.jpg" %}
<!-- {% include figure.html image="team/photos/teachers.jpg" %}
{% include figure.html image="team/photos/conference.jpg" %} -->

{% endcapture %}

{% include grid.html style="square" content=content %}
