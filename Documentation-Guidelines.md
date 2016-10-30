This was inspired from [this issue.](https://github.com/ASAAR/SE2-KaggleComp/issues/81)


# Documentation
According to [Wikipedia](https://en.wikipedia.org/wiki/Software_documentation) there are several types of software documentation, a few of which I have reposted below:  

1. **Requirements** – Statements that identify attributes, capabilities, characteristics, or qualities of a system. This is the foundation for what will be or has been implemented.
2. **Architecture/Design** – Overview of software. Includes relations to an environment and construction principles to be used in design of software components.
3. **Technical** – Documentation of code, algorithms, interfaces, and APIs.
4. **End user** – Manuals for the end-user, system administrators and support staff.


For this project, our [ main README.md](https://github.com/ASAAR/SE2-KaggleComp/blob/master/README.md) takes care of the **Requirements** documentation and some **Architecture/Design** documentation. (Most of the **Architecture/Design** documentation is still in our [drive folder](https://drive.google.com/drive/u/0/folders/0B_C34Fpc9Zf_TDlRUDhlZ0c3WVE) but as this project matures outside of a semester project, this will change.

The current plan for the future of the project is to have a separate README.md that handles the **Architecture/Design** in the `/modules/` folder as that is where **Architecture/Design** is most relevant.  

**Technical** documentation can be found in the source code. This may change in the future.

For the most part, the modules in this project are internal and work only amongst themselves. That makes defining end user a little difficult. The problem being that as the project continues, internal modules tend to lack the end-user documentation that external facing modules are getting. This needs to not be the case. Internal modules have end-users as well, and its us.  

_We are each other's end-users_ and we need to start helping each other out by writing documentation.  
 This means:
- Summaries & Explanations
- Setup instructions
- Usage guidelines
- Examples
- Any additional instructions
- Troubleshooting(where applicable)

And last but not least, **this documentation needs to be prominently displayed upon entering the folder.** Not hidden or embedded in source code. Think about what you use libraries, where do you go to learn about the library or API. The source code? Or the README.md? 