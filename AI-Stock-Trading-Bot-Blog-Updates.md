2/23/2020

I have moved the Console application another project, because it didn't seem useful to anyone.  Started working on a Xamarin Android application in a private repository.  Decided not to share it, because I am using it learning Xamarin.  I picked Xamarin Android over native because I could plug C# .Net libraries into it.  Which forced me to convert all my .Net Core libraries to Standard .Net. 

I would be happy to share my private AI Stock Trading Bot repositories with developers interested in contributing.  Otherwise I am still giving away the only partially completed TD Ameritrade Standard .Net wrapper I know of, with the logic to pull history, account wish lists, and handle orders.

2/9/2020  

I have been very busy since the last post.  Unable to get solid time to be work on the project, without interruptions.  However, I did manage to create mine first stock order today.  Even if it was only through a unit test.  TDA's order object is a bit confusing.  I am only able to create a basic stock limit buy or sell, but that is all the functionality my bot will need for the time being.  

It's a small milestone, but still exciting never the less.  

Someone asked me the other day if my stock trading bot was raking in money yet.  Which is pretty funny.  At this point I am excited for to make me a couple extra cents on my trades.  I freely admit to everyone the way I trade is more like gambling.  I take a guess at a stocks high and low the night before trading day and make a buy that triggers a sell.  Then hope the market goes down early and up in the afternoon.  Then I check to see what happened in the evening after the market has closed.  Evening when I make a good trade, after reviewing the charts I generally see clear opportunities were had I been watching I would have let the stock ride for a large margin.  Worst yet had I been watching I would have cancelled the buy.  Building a few of these tweaks will improve my odds of success.  Even a fraction of a percent improvement is a big deal in this sort of market strategy.  That's really what I am hoping to see in 2020, one tiny function at a time.  

generally I buy 101 shares and try to sell 100 of them for more then the 101 cost me.  My AI bot account won't have enough capital for that.  Instead I am just be testing it on a single share or a handful of them to see how it fairs.  Now that I have orders almost fully mapped out, watch lists, and price quotes mapped out.  Maybe someday very soon I will rake in a pile of pennies..  And that would be pretty cool.

1/26/2020

Well I have been working on this for 30 days.  I am still excited to create a useful stock bot.  I am unsure that it will be useful to anyone other then myself.  

While I was hoping to be much further along by now: I guess you get what you put in.  While I have been trying to work on this most nights.  I have many interruptions my wife, child, and dog take turns.  They all deserve to come before my hobby project and mostly do.  Other times life just gets in the way. 

Currently the Console Program is only good for gathering data.  Hoped to find a better source for by minute data by now, but I was wrong.  Last week searched for by minute data.  [AlgoSeek.com](https://www.algoseek.com/equities/) was the best prices I could find.  At $5 to $10 per year per symbol it reinforced stopping to create a way to save history was not a waste of time.  However I was hoping to answer regression testing data, and move on to more interesting parts of my project.  Once I get more of the API mapped, watching my accounts with notification, and nightly hand trading tackled.  I probably will buy a data for some of the symbols I want to active trade.