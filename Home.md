##Group Name
Virtual Address Space  
www.virtual-address.space

##Group Members  
1. **Brian Quimio** // [GitHub](https://github.com/brianquimio)  
    * Is a 4th year CS student at the University of Texas at Austin. For this project he's on the front-end team, responsible for web layout and visuals. Brian's interested in big data analytics and web development. He had internships at NASA and Zilliant over the course of the last few years. He also enjoys soccer, texas hold 'em, and playing the stock market. 
    * Favorite quote: “Don’t be afraid to fail. Don’t waste energy trying to cover up failure. Learn from your failures and go on to the next challenge. It’s ok to fail. If you’re not failing, you’re not growing.” - H. Stanley Judd
2. **Adam Alloy** // [GitHub](https://github.com/adamalloy)  
    * A senior CS student with a psych minor. He's on the back end team, specializing in RESTful APIs and technical documentation. Like half of Austin, he came here from California and has no intention of leaving. On the side he is building on an online student art gallery and is excited to learn more about web development through this project. His hobbies include writing, rapping, dancing and stand up. 
    * Favorite quote: "Chaos isn't a pit. Chaos is a ladder" - Little Finger
3. **Stephen Perl** // [GitHub](https://github.com/shperl)  
    * Stephen Perl is a senior studying Computer Science at UT Austin, with an Advertising major under his belt. He works at EA as a data analyst and is our team leader for the first phase of the project, using skills he learned at work to keep us organized. He is also on the back end team, specializing in UML and docker. He just got a puppy, word on Slack is the puppy is very cute.
    * Favorite quote: "Is that why it's not working!? If that's, why I'm gonna -incoherent muttering-.   
4. **Steven Zhu** // [GitHub](https://github.com/stevenzhu94)  
    * Steven Zhu is a junior studying Computer Science at UT Austin. His computer science interests include object oriented programming and operating systems. For this project he's on the back-end team, doing tests and debugging. Outside of school he enjoys reading, drawing, gaming, and snowboarding. Although he loves animals, he is deathly allergic to dogs and cats. What a shame.
    * Favorite quote: "Life begins at the end of your comfort zone" - Neale Donald Walsch
5. **Keith Gibson** // [GitHub](https://github.com/kdgbsn)  
    * Keith Gibson is coming back to school for his second degree in Computer Science. His first degree is in Anthropology. He's on the front-end team for this project. He's a master at working under pressure. When he's not studying Keith enjoys riding around on his motorcycle with his wife. 
    * Favorite quote: "Make a man a fire, and he will be warm for a night. Set a man on fire, and he will be warm for the rest of his life" - Terry Prachet

## GitHub Tips  
Switching branches. Make sure before you switch you've committed your changes  

    git checkout myBranchName

Pushing changes to the dev repo  

    git checkout dev    
    git add file(s)
    git status
    git commit -m "Your Message"
    git pull //Makes sure the repo is up to date; No changes were made by anyone on the team
    //If merge conflicts
    git status
    *Fix Files*
    git commit -m "Merging"
    git push

Merging master with dev  

    git checkout master
    git merge dev
    //If there's a conflict
    git status
    *Fix files* 
    git commit -m "Your Message"
    git push

QA

    git checkout -b temp && git pull dev