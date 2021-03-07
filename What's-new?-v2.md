# Planned for March, 2021
The focus for [work in March](https://github.com/robby1066/keepposted-help/milestone/3) will be:

- New templates for AMA/AUA (as me anything / ask us anything) messages
- Making it easier to use multiple cameras (including software cameras)
- Improve documentation, instruction, and notifications


---


# What got done in February, 2021
The [goals for February](https://github.com/robby1066/keepposted-help/milestone/2?closed=1) were:
1. Creating a new way of collaborating with people on messages
2. Accessibility improvements
3. Making the process of sharing messages with other people easier

I'm really happy with how all three areas turned out. I'm psyched to share this update! 🥳 🥳 🥳

Watch a Keep Posted message about this month's updates, or keep reading below!

[<img src="images/february-updates-overview.png" width="50%" alt="Watch Keep Posted Updates">](https://robby.keepposted.io/msg/133-9fc3d7152ba9336a670e36d0ed79bc43)


## <img src="images/new-feature.svg" alt="New Feature" /><br/>Roundtable Message Template

> <img src="images/why-it-matters.svg" alt="New Feature" /><br/>
> **Daily standups shouldn’t disrupt people from their focused work**

In a roundtable message, multiple speakers respond to a single question or topic. It's an easy way to include the whole team in a message, and it works well for quick status updates or "get to know each other" type messages.

This feature also introduces a new way to invite people to join a message. Rather than explicitly inviting participants, the message creator can share a preview link that will give team members the option of opting in. 

This is less work for the creator, and gives participants control over whether or not they want to join a message.

<img src="images/template-roundtable-message-raw-compact.png" width="80%" alt="Roundtable Messages User Interface" />

- [Documentation for roundtable messages](https://github.com/robby1066/keepposted-help/wiki/Message-template:-Roundtable-messages)
- [Background information](https://github.com/robby1066/keepposted-help/issues/23)


## 2. Accessibility Improvements

### 2.1 Allow Messages To Contain Closed Captions Or Subtitles
Having a text alternative to the audio in the message lets team members who can't use audio access the content of the message. These may be deaf members, or members who are viewing the message in a noisy environment.

In this first version of captions support, the captions file needs to be created in a third party tool such as [Rev](https://www.rev.com) or [Happy Scribe](https://www.happyscribe.com/). There appear to be many other options. [Here is a great list of captioning resources](https://meryl.net/captioned-videos-complete-guide/#captionsoftware)

I'm looking into options for having captions automatically generated within Keep Posted itself, and that functionality may be added in the future.

Here is a demonstration of a Keep Posted message with captions included:

[<img src="images/captions-video-thumb.png" width="50%" alt="Clickable thumbnail of a video demonstrating captions in Keep Posted" />](https://robby.keepposted.io/msg/117-eb160de1de89d9058fcb0b968dbbbd68)

- [Documetation for working with closed captions](https://github.com/robby1066/keepposted-help/wiki/Adding-closed-captions)
- [Background information](https://github.com/robby1066/keepposted-help/issues/7)

### 2.2 Add Page Titles To All Pages Within The Application
Well-written page titles are an important navigation tool for users with visual disabilities because they are the page element announced by screen-reading software.

This also benefits anyone who bookmarks a page within the app or regularly works with multiple tab open.

All pages within the Keep Posted app now have descriptive page titles.

[Background information](https://github.com/robby1066/keepposted-help/issues/24)

### 2.3 Create An Accessibility Statement
An accessibility statement demonstrates a commitment to accessibility and helps people with questions about accessibility quickly get answers without having to dig through the app on their own to discover if it will or won't suit their needs.

Keep Posted now has an [accessibility statement](https://www.keepposted.io/accessibility-statement) prominently displayed in the footer of the main information page. It will be updated as improvements are made.

[<img src="images/accessibility-statement-thumb.png" width="50%" alt="Thumbnail of Keep Posted's accessibility statement page" />](https://www.keepposted.io/accessibility-statement)

- [Background information](https://github.com/robby1066/keepposted-help/issues/22)

### 2.4 Add Skip Links For Keyboard Navigation Within The Application
Skip-navigation links give keyboard-only users a way to get to the main section of the page more quickly.

<img src="images/skip-links-animation.gif" width="80%" alt="Animation demonstrating skip links" />

Depending on the page, there may be options for skipping over the global navigation and skipping over sectional navigation. (example: skip over the clip list on a clip detail page)

- [Background information](https://github.com/robby1066/keepposted-help/issues/12)

### 2.5 Make The Entire Application Keyboard-Accessible
Many people with motor disabilities rely on a keyboard, a modified keyboard, or other hardware that mimics the functionality of a keyboard. For Keep Posted to work well for these people, it must function without the use of a mouse in both the application (for message creators and admins) and the message display page (for message viewers). 

For keyboard accessibility, the following is important: 
- Clear visual indicators when an interactive element has keyboard focus
- Logical navigation order as someone moves through the page
- Forms and dialogs are able to be interacted with via the keyboard

With [one known excpetion](https://github.com/robby1066/keepposted-help/issues/42) (which is planned to be fixed in March), Keep Posted should now be fully keyboard accessible.

- [Background information on message page](https://github.com/robby1066/keepposted-help/issues/1)
- [Bug: Can't navigate into clips from the clips sidebar using keyboard navigation](https://github.com/robby1066/keepposted-help/issues/29)
- [Bug: When using keyboard navigation, focus gets stuck in the edit message title field](https://github.com/robby1066/keepposted-help/issues/28)
- [Bug: Tab order on message display page includes a lot of hidden elements](https://github.com/robby1066/keepposted-help/issues/30)


## 3. Message Sharing

### 3.1 Make It Possible To Share To Slack Channels Other Than `#general`
When sharing a message to a connected Slack workspace, it doesn't always make sense to share the message with the entire workspace in the `#general` channel. Often the message is meant for a specific group. Now you can select any public channel that the Keep Posted app has been added to as the message destination. 

<img src="images/message-slack-send-raw.png" width="80%" alt="Keep Posted's message sharing interface, with Slack expanded" />

Additionally, the text of the Slack message is editable now, and supports emoji, shortcodes, and `@` mentions, just like a normal message in Slack would. This gives the message creator more control over the presentation of the message.

- [Documentation for sharing messages in Slack](https://github.com/robby1066/keepposted-help/wiki/Sharing-messages-with-your-team-(and-others)#sharing-a-message-in-slack)
- [Background information](https://github.com/robby1066/keepposted-help/issues/26)

### 3.2 Allow Copying/Pasting Of Rich-Text Invitations
Sharing a plain URL is often clunky and lacks context that the viewers ought to have. A pastable invitation text option will give the message viewer more information about what the message is and why they should view it.

<img src="images/message-invitation-raw.png" width="80%" alt="Keep Posted's message interface, with the invitation text expanded" />

Copied invitations include:
- A call to action including the name of the message creator (example: "Robby invites you to watch a Keep Posted message")
- The title of the message
- A thumbnail of the first clip in the message
- A link to the message

The text of the invitation is also editable, so the creator can adjust it however they want.

Invitations include a plain-text and rich-text version automatically, so they should work anywhere that you try to paste them.

- [Documentation for sharing messages with an invitation](https://github.com/robby1066/keepposted-help/wiki/Sharing-messages-with-your-team-(and-others)#sharing-a-message-with-the-invitation)
- [Background information](https://github.com/robby1066/keepposted-help/issues/6)



## Other New Features

### Add A Preview Page For Messages That Are Not Complete Yet
Some message types need input from other team members _before_ the message has been completed. For instance, the Roundtable message template allows people to decide whether to opt-in to join the message. 

<img src="images/message-preview.png" width="80%" alt="Message preview page" />

A message preview page creates a home for in-progress features when the message requires it. There will more use cases for this coming soon!

- [Background information](https://github.com/robby1066/keepposted-help/issues/37)


## Fixed Bugs & Random Polish
- [Convert `expandable` elements to use HTML Detail tags](https://github.com/robby1066/keepposted-help/issues/5)
- [Message preview pages have incorrect open graph tags](https://github.com/robby1066/keepposted-help/issues/38)
- [A participant can't view the preview page after they've recorded a clip](https://github.com/robby1066/keepposted-help/issues/40)
- [Status messages (flash messages) on mobile are unstyled](https://github.com/robby1066/keepposted-help/issues/41)
- [Deleting a message from the message detail page leads to an error page](https://github.com/robby1066/keepposted-help/issues/32)


---


# What got done in January, 2021

## New Features
January brought Keep Posted a new message template for meeting preparation, iOS support for message recording, a help/documentation center, and emoji support in clip titles. 🤘

- Keep Posted now [works pretty well on iOS](https://github.com/robby1066/keepposted-help/issues/14) (It's slightly different than how it works everywhere else, and it still doesn't work on Safari for Desktop on MacOS)
- New Template: [Prepare participants for upcoming meetings](https://github.com/robby1066/keepposted-help/wiki/Creating-a-message#Meeting-preparation)
- You can now [edit the title](https://github.com/robby1066/keepposted-help/issues/8) of Keep Posted messages
- Keep Posted now has [documentation](https://github.com/robby1066/keepposted-help/wiki/) and [an issue tracker](https://github.com/robby1066/keepposted-help/issues)
- Messages are now [hidden from search index robots](https://github.com/robby1066/keepposted-help/issues/10)

## Polished details
- When creating new clips, [keyboard focus automatically goes to the subject field](https://github.com/robby1066/keepposted-help/issues/11) 

## Fixed Bugs
- Title cards now [support emoji](https://github.com/robby1066/keepposted-help/issues/18) 🎉🎉🎉
- It's no longer possible to [attempt to build an empty message](https://github.com/robby1066/keepposted-help/issues/20)
- Message navigation is [now visible when the browser is in dark mode](https://github.com/robby1066/keepposted-help/issues/3)
- Message player [navigation is now expandable](https://github.com/robby1066/keepposted-help/issues/4) on Mobile
