<img align="right" width="30%" height="auto" src="https://github.com/jcostello93/node-red-contrib-node-reddit/blob/master/screenshots/nodes.png">


Welcome to the node-red-contrib-node-reddit wiki!

#### Table of Contents 
**[Nodes](#nodes)**
1. [Config](#config)  
1. [Stream](#stream)  
1. [Get](#get)  
1. [Create](#create)  
1. [Reply](#reply)  
1. [Search](#search)  
1. [Edit](#edit)  
1. [Delete](#delete)  
1. [React](#config)


**[Dynamically populating fields](#dynamically-populating-fields)**

**[Contributors](#contributors)**

**[References](#references)**

# Nodes

## Config

Authentication for the Reddit API

### Details
To create a Reddit app and obtain its Client ID and Client Secret, log in to your Reddit account and visit [this link](https://ssl.reddit.com/prefs/apps/).

There are 3 ways to provide authentication:

* _Username/password:_ For long-term access. Possible for script-type apps only.
* _Refresh token:_ For long-term access. Visit [here](https://not-an-aardvark.github.io/reddit-oauth-helper/) to generate a token.
* _Access token:_ For short-term access. Expires in one hour. Visit [here](https://not-an-aardvark.github.io/reddit-oauth-helper/) to generate a token

## Stream
Stream submissions and comments from a subreddit or PMs from your inbox.

### Inputs
<dl class="message-properties">
<dt>stream <span class="property-type">selection</span></dt>
<dd> choose comments, submissions, or PMs.</dd>
<dt>subreddit <span class="property-type">string</span></dt>
<dd> the subreddit to stream (unused for PMs).</dd>
<dt>filter <span class="property-type">selection</span></dt>
<dd> choose which type of messages to stream from Inbox</dd>
<dt class="optional">mark as read <span class="property-type">checkbox</span></dt>
<dt class="optional">polltime <span class="property-type">number</span></dt>
<dd> the refresh rate in seconds.</dd>
<dt class="optional">timeout <span class="property-type">number</span></dt>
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
#### Prefixes
<p>Exclude the "r/" when entering your <code>subreddit</code>. "r/<code>subreddit</code>" will be 
used for the display name if <code>name</code> is left empty.
</p>
<p>"u/<code>credentials.username</code>" will be used for the display name if <code>name</code> is left empty.
</p>

#### Polltime
<p>The <code>polltime</code> is the number of seconds (between 2 and 3600) that the stream polls for updates.
Reddit enforces a ratelimit of 30 polls per minute. If your stream continues to hit the ratelimit, consider
increasing the <code>polltime</code>.
</p>

#### Timeout
<p>The <code>timeout</code> will stop the stream after the desired number of seconds.
If left blank, the stream will continue until the node is deleted from the flow, an error is thrown,
or node-RED is shutdown.
</p>

## Get
Get submissions, comments, or personal messages from a subreddit, user, your inbox or the listing’s id, according to its configuration.

### Inputs
<dl class="message-properties">
<dt>type
</dt>
<dd> the type of content to be retrieved </dd>
<dt>source 
</dt>
<dd> the source of the content</dd>
<dt class="optional">subreddit 
</dt>
<dd> the subreddit from which submissions or comments will be retrieved</dd>
<dt class="optional">user 
</dt>
<dd> the user who submitted the submissions or comments</dd>
<dt class="optional">content_id 
</dt>
<dd> the id of the listing to be retrieved</dd>
<dt class="optional">sort 
</dt>
<dd> the sorting method for the Reddit content</dd>
<dt class="optional">time 
</dt>
<dd> the time range for the Reddit content</dd>
<dt class="optional">fetch_all
</dt>
<dd> the option to retrieve all possible content</dd>
<dt class="optional">limit
</dt>
<dd> the number of listings to be retrieved</dd>
<dt class="optional">depth
</dt>
<dd> an upper bound for replies in the comment tree</dd>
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
#### Prefixes
<p>Exclude the "r/" when entering a <code>subreddit</code> and the "u/" when entering a <code>user</code></p>

#### Populating fields
<p>All text input properties may be hardcoded via text or dynamically populated via mustache syntax relative to the incoming msg object.</p>
<p>For example, if the target <code>subreddit</code> is located in <code>msg.payload.target</code>, then you can fill in <code>{{payload.target}}</code> in the <code>subreddit</code> field.</p>

#### Comments
<p>When a subreddit is the source, the newest comments from the subreddit are retrieved.</p>
<p>When a submission is the source, a comment tree is retrieved, broken up by the parent comments. Replies to these comments, if any, will be in <code>msg.payload.replies</code>.</p>

#### Fetch all
<p>
The <code>fetch_all</code> property is only accessible when retrieving comments or submissions from a user, your own PMs, or comments from a submission. 
If set to <code>false</code>, the limit option will determine the number of listings to be retrieved. The Reddit API docs outline the rate limits. 
</p>

## Create
Create a new Reddit submission or PM.

### Inputs
<dl class="message-properties">
<dt>type 
<dd> choose self-, link-,  or cross-post, or PM.</dd>
<dt>subreddit 
<dd> the subreddit to submit to.</dd>
<dt>title 
<dd> the title of the submission.</dd>
<dt>text 
<dd> the text of a self-post.</dd>
<dt>url 
<dd> the url of a link-post.</dd>
<dt>original 
<dd> the original listing name for a cross-post.</dd>
<dt>recipient 
<dd> the recipient of the PM.</dd>
<dt>subject 
<dd> the subject of the PM.</dd>
<dt>message 
<dd> the mesage of a PM.</dd>
</dl>

### Outputs
#### Standard output
<dl class="message-properties">
<dt>payload 
<dd> the name of the new listing</dd>
</dl>

#### Standard error
<dl class="message-properties">
<dt>payload 
<dd>the standard error of the command.</dd>
</dl>

### Details
#### Prefixes
<p>Exclude the "r/" when entering your <code>subreddit</code>. "r/<code>subreddit</code>" will be 
used for the display name if <code>name</code> is left empty.
</p>
<p>Exclude the "u/" when entering your <code>recipient</code>. "u/<code>recipient</code>" will be
used for the display name if <code>name</code> is left empty.
</p>

#### Populating fields
<p>All text input properties may be hardcoded via text or dynamically populated via mustache syntax relative to the incoming msg object.</p>
<p>For example, if the target <code>subreddit</code> is located in <code>msg.payload.target</code>, then you can fill in <code>{{payload.target}}</code> in the <code>subreddit</code> field.</p>

## Reply
Reply to Reddit submissions, comments, or PMs

### Inputs
<dl class="message-properties">
<dt>type
</dt>
<dd> the type of content to be replied to </dd>
<dt>content_id
</dt>
<dd> the id of the Reddit content to be replied to</dd>
<dt>text
</dt>
<dd> the body of the response </dd>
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
#### Populating fields
<p><code>content_id</code> and <code>text</code> may be hardcoded via text or dynamically populated via mustache syntax relative to the incoming msg object.</p>
<p>For example, if the target <code>content_id</code> is located in <code>msg.payload.target</code>, then you can fill in <code>{{payload.target}}</code> in the <code>content_id</code> field.</p>


## Search
Perform a Reddit search query in a subreddit.

### Inputs
<dl class="message-properties">
<dt>subreddit
</dt>
<dd> the subreddit to be searched </dd>
<dt>query
</dt>
<dd> the search query</dd>
<dt>time
</dt>
<dd> the time range of the search results </dd>
<dt>sort
</dt>
<dd> the sort filter for the results </dd>
</dl>

### Outputs
#### Standard output
<dl class="message-properties">
<dt>payload 
<dd> details of the submission. </dd>
</dl>

#### Standard error
<dl class="message-properties">
<dt>payload 
<dd>the standard error of the command.</dd>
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
#### Prefixes
<p>Exclude the "r/" when entering a <code>subreddit</code> and the "u/" when entering a <code>user</code></p>

#### Populating fields
<p><code>content_id</code> and <code>text</code> may be hardcoded via text or dynamically populated via mustache syntax relative to the incoming msg object.</p>
<p>For example, if the target <code>query</code> is located in <code>msg.payload.target</code>, then you can fill in <code>{{payload.target}}</code> in the <code>query</code> field.</p>


## Edit
Edit a Reddit submission or comment.

### Inputs
<dl class="message-properties">
<dt>content_id
</dt>
<dd> the Reddit id of the content to be edited. </dd>
<dt>type
</dt>
<dd> the type of the content to be edited. </dd>
<dt>text<span class="property-type">string</span></dt>
<dd> the edited content. </dd>
</dl>

### Outputs
#### Standard output
<dl class="message-properties">
<dt>payload 
<dd> details of the edited comment or submission.</dd>
</dl>

#### Standard error
<dl class="message-properties">
<dt>payload 
<dd>the standard error of the command.</dd>
</dl>

### Details
#### Ownership
<p>You can only edit your own Reddit content.</p>

#### Populating fields
<p>All text input properties may be hardcoded via text or dynamically populated via mustache syntax relative to the incoming msg object.</p>
<p>For example, if the target <code>content_id</code> is located in <code>msg.payload.target</code>, then you can fill in <code>{{payload.target}}</code> in the <code>content_id</code> field.</p>

## Delete
Delete a Reddit submission, comment, or PM.

### Inputs
<dl class="message-properties">
<dt>content_id
</dt>
<dd> the Reddit id of the content to be deleted. </dd>
<dt>type
</dt>
<dd> the type of the content to be deleted. </dd>
</dl>

### Outputs
#### Standard output
<dl class="message-properties">
<dt>none
</dl>

### Details
#### Ownership
<p>You can only delete your own Reddit content.</p>

#### Populating fields
<p>All text input properties may be hardcoded via text or dynamically populated via mustache syntax relative to the incoming msg object.</p>
<p>For example, if the target <code>content_id</code> is located in <code>msg.payload.target</code>, then you can fill in <code>{{payload.target}}</code> in the <code>content_id</code> field.</p>
    

#### Standard error
<dl class="message-properties">
<dt>payload 
<dd>the standard error of the command.</dd>
</dl>

## React
Save/unsave and/or vote/unvote on Reddit content.

### Inputs
<dl class="message-properties">
<dt>content_id
</dt>
<dd> the Reddit id of the content. </dd>
<dt>type
</dt>
<dd> the type of the content. </dd>
</dl>

### Outputs
#### Standard output
<dl class="message-properties">
<dt>none 
</dl>

#### Standard error
<dl class="message-properties">
<dt>payload 
<dd>the standard error of the command.</dd>
</dl>

### Details
#### Populating fields
<p>All text input properties may be hardcoded via text or dynamically populated via mustache syntax relative to the incoming msg object.</p>
<p>For example, if the target <code>content_id</code> is located in <code>msg.payload.target</code>, then you can fill in <code>{{payload.target}}</code> in the <code>content_id</code> field.</p>

# Dynamically populating fields
For all nodes other than config and stream, all text fields may be hardcoded via text or dynamically populated via mustache syntax relative to the incoming msg object.

For example, let's say you're getting hot submissions from a subreddit using the get node. If the target <code>subreddit</code> is located in <code>msg.payload.target</code>, then you can fill in <code>{{payload.target}}</code> in the <code>subreddit</code> field.

# Contributors
* [John Costello](mailto:jcostelllo93@gmail.com)
* [William Sabbatini](mailto:sabbatiw@oregonstate.edu)
* [Lucy Song](mailto:songle@oregonstate.edu)

# References
* [Reddit API docs](https://www.reddit.com/dev/api/)
* [Snoowrap docs](https://not-an-aardvark.github.io/snoowrap/) 
* [Node-RED docs](https://nodered.org/docs/)