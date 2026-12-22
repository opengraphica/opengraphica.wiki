OpenGraphica is an open source tool. These rules apply to the development OpenGraphica itself, and thus they only speak of the core application. Anyone can download OpenGraphica and embed it in their own website, modify the source code to otherwise break these rules.

You can trust these rules are followed only specifically on official hosts like https://opengraphica.com or your own fresh unmodified copy cloned from https://github.com/opengraphica/.

## Local Processing

All of OpenGraphica's features process information locally on the user's device. Essentially, all features that **should** work technically without an internet connection, do not use the internet whatsoever. There isn't a concept of "cloud computing", for example, connecting to a server farm to process some image effect.

This aligns with the core value of **ownership**.

## Internet Access Only When Requested

Some features by design use your internet connection. For example, you can decide to configure a login to a WebDAV server to save your files remotely. All internet-connected features only connect to the internet at your request, to do the specific thing you requested to be done and nothing more.

This aligns with the core value of **control**.

## No Data Collection

Besides the fact that as you access features of the application, only the necessary files to run each feature are downloaded from the server hosting OpenGraphica (thus server-side analytics are somewhat possible to vaguely tell which tools you are using), there are no trackers, analytics, or background data collection processes inside of the OpenGraphica codebase itself. Nothing inside OpenGraphica is collecting information about you, what you're working on, or how you use the tool.

This aligns with the core value of **privacy**.

## No Judgement

No feature of OpenGraphica will attempt to analyze what you're doing or restrict you from doing it. Tools just do as they are told.

This aligns with the core value of **open expression**.