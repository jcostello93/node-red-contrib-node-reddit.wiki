Welcome to the node-red-contrib-node-reddit wiki!

##### Table of Contents 
1. [Config](#config)  
1. [Stream](#stream)  
1. [Get](#get)  
1. [Create](#create)  
1. [Reply](#reply)  
1. [Search](#search)  
1. [Edit](#edit)  
1. [Delete](#delete)  
1. [React](#config)

## Config

Authentication for the Reddit API

### Details
To create a Reddit app and obtain its Client ID and Client Secret, log in to your Reddit account and visit this link.

There are 3 ways to provide authentication:

* _Username/password:_ For long-term access. Possible for script-type apps only.
* _Refresh token:_ For long-term access. Visit here to generate a token.
* _Access token:_ For short-term access. Expires in one hour. Visit here to generate a token

## Stream

<h3>Inputs</h3>
      <dl class="message-properties">
        <dt>credentials <span class="property-type">config node</span></dt>
        <dd> your reddit credentials.</dd>
        <dt class="optional">name <span class="property-type">string</span></dt>
        <dd> the name of this node.</dd>
        <dt>stream <span class="property-type">selection</span></dt>
        <dd> choose comments, submissions, or PMs.</dd>
        <dt>subreddit <span class="property-type">string</span></dt>
        <dd> the subreddit to stream (unused for PMs).</dd>
        <dt>filter <span class="property-type">selection</span></dt>
        <dd> choose which type of messages to stream from Inbox</dd>
        <dt class="optional">mark as read <span class="property-type">checkbox</span></dt>
        <dt class="optional">timeout <span class="property-type">number</span></dt>
        <dd> the length of time to stream in seconds.</dd>
      </dl>

## Get

## Create

## Reply

## Search

## Edit

## Delete

## React


