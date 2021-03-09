# Planned for March, 2021
The focus for [work in March](https://github.com/robby1066/keepposted-help/milestone/3) will be:

- New templates for AMA/AUA (as me anything / ask us anything) messages
- Making it easier to use multiple cameras (including software cameras)
- Improve documentation, instruction, and notifications

Have an idea for making Keep Posted better? [Let's talk](#feedback)!!


---


# What got done in February, 2021
I'm really happy with how [the work planned for February](https://github.com/robby1066/keepposted-help/milestone/2?closed=1) turned out, and I'm psyched to share this update! 🥳 🥳 🥳

The focus in February was on a new collaborative message type, _(a lot of)_ accessibility improvements, and new ways to share messages with the team.

Watch a Keep Posted message about this month's updates, or keep reading below!

[<img src="images/february-updates-overview.png" alt="Watch Keep Posted Updates">](https://robby.keepposted.io/msg/133-9fc3d7152ba9336a670e36d0ed79bc43)

<br/>

## <img src="images/new-feature.svg" alt="New Feature" /> <img src="images/message-creation.svg" alt="New Feature" /><br/>Roundtable Message Template

> <img src="images/why-it-matters.svg" alt="New Feature" /><br/>
> **Daily standups shouldn’t disrupt people from their focused work**

In a roundtable message, multiple speakers can respond to a single question or topic. It's an easy way to include the whole team in a message, and it works well for quick status updates or "get to know each other" type messages.

This feature also introduces a new way to invite people to join a message by sharing a preview link that will give team members the option of opting in. 

This is less work for the creator, and gives participants control over whether or not they want to join a message.

<img src="images/template-roundtable-message-raw-compact.png" alt="Roundtable Messages User Interface" />

- [Documentation for roundtable messages](https://github.com/robby1066/keepposted-help/wiki/Message-template:-Roundtable-messages)
- [Background information](https://github.com/robby1066/keepposted-help/issues/23)

<br/>

## <img src="images/new-feature.svg" alt="New Feature" /> <img src="images/accessibility.svg" alt="Accessibility" /><br/>Messages Can Have Closed Captions

> <img src="images/why-it-matters.svg" alt="New Feature" /><br/>
> **Nobody should get left out of important communication**

If some people on the team can't use audio, providing a text alternative lets them access the content of the message. These may be deaf members, or members who are viewing the message in a noisy environment.

Captions files can be attached to any Keep Posted message.

Currently the captions file needs to be created in a third party tool such as [Rev](https://www.rev.com) or [Happy Scribe](https://www.happyscribe.com/). [Here is a great list of captioning resources](https://meryl.net/captioned-videos-complete-guide/#captionsoftware)

This message (which includes captions) goes into more detail about the workflow of generating a captions file:

[<img src="images/captions-video-thumb.png" alt="Clickable thumbnail of a video demonstrating captions in Keep Posted" />](https://robby.keepposted.io/msg/117-eb160de1de89d9058fcb0b968dbbbd68)

- [Documetation for working with closed captions](https://github.com/robby1066/keepposted-help/wiki/Adding-closed-captions)
- [Background information](https://github.com/robby1066/keepposted-help/issues/7)

<br/>

## <img src="images/new-feature.svg" alt="New Feature" /> <img src="images/accessibility.svg" alt="Accessibility" /><br/>Add An Accessibility Statement

> <img src="images/why-it-matters.svg" alt="Why it matters" /><br/>
> **If accessibility matters to you, you should be able to easily figure out if it matters to me**

An accessibility statement helps people with questions about accessibility quickly get answers without having to dig through the app on their own to discover if it will or won't suit their needs.

Keep Posted now has an [accessibility statement](https://www.keepposted.io/accessibility-statement) prominently displayed in the footer of the home page. It will be updated as improvements are made.

[<img src="images/accessibility-statement-thumb.png" alt="Thumbnail of Keep Posted's accessibility statement page" />](https://www.keepposted.io/accessibility-statement)

- [Background information](https://github.com/robby1066/keepposted-help/issues/22)

<br/>

## <img src="images/new-feature.svg" alt="New Feature" /> <img src="images/accessibility.svg" alt="Accessibility" /><br/>Add Skip Links For Keyboard Navigation

> <img src="images/why-it-matters.svg" alt="Why it matters" /><br/>
> **What if _you_ had to hit `TAB` 15 times before you could do anything on a web page?**

Skip links are not visible when using a mouse, but give keyboard-only users a way to quickly get to the main content of the page by skipping over the navigation sections.

<img src="images/skip-links-animation.gif" alt="Animation demonstrating skip links" />

- [Background information](https://github.com/robby1066/keepposted-help/issues/12)

<br/>

## <img src="images/improvement.svg" alt="Improvement" /> <img src="images/accessibility.svg" alt="Accessibility" /><br/>Add Page Titles To All Pages Within The Application

> <img src="images/why-it-matters.svg" alt="Why it matters" /><br/>
> **Without page titles, it's _really_ difficult for people using assistive technologies to understand what page they're on**

Well-written page titles are an important navigation tool for people with visual disabilities because they are the first page element announced by screen-reading software.

This also benefits anyone who bookmarks a page within the app or regularly works with multiple tab open.

All pages within the Keep Posted app now have descriptive page titles.

[Background information](https://github.com/robby1066/keepposted-help/issues/24)

<br/>

## <img src="images/improvement.svg" alt="Improvement" /> <img src="images/accessibility.svg" alt="Accessibility" /><br/>Make The Entire Application Keyboard-Accessible

> <img src="images/why-it-matters.svg" alt="Why it matters" /><br/>
> **The ability to use a mouse should't be a requirement for communicating with your team**

Many people with motor disabilities rely on a keyboard, a modified keyboard, or other hardware that mimics the functionality of a keyboard. For Keep Posted to work well for these people, it must function without the use of a mouse in both the application (for message creators and admins) and the message display page (for message viewers). 

This month, the following items were added or improved: 
- Clear visual indicators when an interactive element has keyboard focus
- Logical navigation order as someone moves through the page
- Forms and dialogs are able to be interacted with via the keyboard

With [one known excpetion](https://github.com/robby1066/keepposted-help/issues/42) (which is planned to be fixed in March), Keep Posted should now be fully keyboard accessible.

- [Background information on message page](https://github.com/robby1066/keepposted-help/issues/1)
- [Bug: Can't navigate into clips from the clips sidebar using keyboard navigation](https://github.com/robby1066/keepposted-help/issues/29)
- [Bug: When using keyboard navigation, focus gets stuck in the edit message title field](https://github.com/robby1066/keepposted-help/issues/28)
- [Bug: Tab order on message display page includes a lot of hidden elements](https://github.com/robby1066/keepposted-help/issues/30)

<br/>

## <img src="images/new-feature.svg" alt="New Feature" /> <img src="images/message-sharing.svg" alt="Message Sharing" /><br/>Share To Slack Channels Other Than `#general`

> <img src="images/why-it-matters.svg" alt="Why it matters" /><br/>
> **You probably don't want to share _every_ single message with the entire company**

When sharing a message to a connected Slack workspace, it doesn't always make sense to share the message with the entire workspace in the `#general` channel. Often the message is meant for a specific group. Now you can select any public channel that the Keep Posted app has been added to as the message destination. 

<img src="images/message-slack-send-raw.png" alt="Keep Posted's message sharing interface, with Slack expanded" />

Additionally, the text of the Slack message is editable now, and supports emoji, shortcodes, and `@` mentions, just like a normal message in Slack would. This gives the message creator more control over the presentation of the message.

- [Documentation for sharing messages in Slack](https://github.com/robby1066/keepposted-help/wiki/Sharing-messages-with-your-team-(and-others)#sharing-a-message-in-slack)
- [Background information](https://github.com/robby1066/keepposted-help/issues/26)

<br/>

## <img src="images/new-feature.svg" alt="New Feature" /> <img src="images/message-sharing.svg" alt="Message Sharing" /><br/>Add Copy-and-paste Rich-Text Invitations

> <img src="images/why-it-matters.svg" alt="Why it matters" /><br/>
> **Because just sharing a URL link can be cryptic and weird**

Sharing a plain URL is often clunky and lacks context that the viewers ought to have. A pastable invitation text option will give the message viewer more information about what the message is and why they should view it.

<img src="images/message-invitation-raw.png" alt="Keep Posted's message interface, with the invitation text expanded" />

Copied invitations include:
- A call to action including the name of the message creator (example: "Robby invites you to watch a Keep Posted message")
- The title of the message
- A thumbnail of the first clip in the message
- A link to the message

The text of the invitation is also editable, so the creator can adjust it however they want.

Invitations include a plain-text and rich-text version automatically, so they should work anywhere that you try to paste them.

- [Documentation for sharing messages with an invitation](https://github.com/robby1066/keepposted-help/wiki/Sharing-messages-with-your-team-(and-others)#sharing-a-message-with-the-invitation)
- [Background information](https://github.com/robby1066/keepposted-help/issues/6)

<br/>

## <img src="images/new-feature.svg" alt="New Feature" /><br/>Add A Preview Page For Messages That Are Not Complete Yet

> <img src="images/why-it-matters.svg" alt="Why it matters" /><br/>
> **Opens up new possibilities for team participation**

Some message types need input from other team members _before_ the message has been completed. For instance, the Roundtable message template allows people to decide whether to opt-in to join the message. 

<img src="images/message-preview.png" alt="Message preview page" />

A message preview page creates a home for in-progress features when the message requires it. There will more use cases for this coming soon!

- [Background information](https://github.com/robby1066/keepposted-help/issues/37)

<br/>

## <img src="images/bug-fixes.svg" alt="Bug Fixes" /> <img src="images/improvement.svg" alt="Improvement" /><br/>Fixed Bugs & Random Polish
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

---

# Feedback
I'd really love to hear input on video messaging, team communication, and generally staying connected like a human being.

You can [report a bug or suggest a new feature idea](https://github.com/robby1066/keepposted-help/issues/new/choose) in the [issues section](https://github.com/robby1066/keepposted-help/issues). Or, if you just want to email me, [you can do that here](mailto:robby@keepposted.io).

<br/><br/><br/><br/><br/><br/>
