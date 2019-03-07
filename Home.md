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

### Inputs
<dl class="message-properties">
<dt>credentials 
<dd> your reddit credentials.</dd>
<dt class="optional">name 
<dd> the name of this node.</dd>
<dt>stream 
<dd> choose comments, submissions, or PMs.</dd>
<dt>subreddit 
<dd> the subreddit to stream (unused for PMs).</dd>
<dt>filter 
<dd> choose which type of messages to stream from Inbox</dd>
<dt class="optional">mark as read 
<dd> option to mark incoming PMs as read</dd>
<dt class="optional">timeout 
<dd> the length of time to stream in seconds.</dd>
</dl>

### Outputs
#### Standard output
<dl class="message-properties">
<dt>payload 
<dd> details of the comment, submission, or PM.</dd>
</dl>

#### Standard error
<dl class="message-properties">
<dt>payload 
<dd>the standard error of the command.</dd>
</dl>

### Details
<p>Exclude the "r/" when entering your <code>subreddit</code>. "r/<code>subreddit</code>" will be 
used for the display name if <code>name</code> is left empty.
</p>
<p>"u/<code>credentials.username</code>" will be used for the display name if <code>name</code> is left empty.
</p>
<p>The <code>timeout</code> will stop the stream after the desired number of seconds.
If left blank, the stream will continue until the node is deleted from the flow, an error is thrown,
or node-RED is shutdown.
</p>
## Get

## Create

## Reply

## Search

## Edit

## Delete

## React


