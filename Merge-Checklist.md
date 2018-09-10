## Place this checklist prior to merging pull requests:

### Technical Correctness
- [ ] Are the filenames and paths in the docs consistent with the example code?
- [ ] Are the config files in the docs consistent with the example code?
- [ ] Are changes verified to pass tests?
- [ ] Could you follow along easily?
- [ ] Do all commands and configuration have an explanation of what they do?
> _For example, "Move into the `/root/navigators-guide/example-code/02-scale/ch04` directory."_

> _For another example, "Running `while true; curl -k example.com; sleep 1; done` will repeatedly request connections to your website."_
- [ ] Do all commands and configuration have context of why they're necessary?
> _For example, "This is the directory that contains the scripts and configuration for this chapter."_

> _For another example, "You can see which backend Droplets respond in the output, which lets you verify both that the service is responding and that it's reaching all of the healthy Droplets you added to the backend."_
- [ ] Does the chapter include a way for the reader to verify that the infrastructure they set up works and accomplishes the goal of the chapter?

### Style
- [ ] Does the chapter follow the structure of the [chapter template](https://github.com/digitalocean/navigators-guide/wiki/Chapter-Template)*?
- [ ] Does the chapter use consistent voice (e.g. first person plural) throughout?
- [ ] Do you include links to within the GitHub repository when you mention files?

### Polish
- [ ] Did a spellchecker catch any typos?
- [ ] Are all technical terms capitalized consistently and correctly?
- [ ] Are there any TODOs that can be moved to GitHub issues — or just addressed?
- [ ] Are there any DO product docs links that need to be updated from Community to digitalocean.com/docs?
- [ ] Do you use `code formatting` for commands and filenames?