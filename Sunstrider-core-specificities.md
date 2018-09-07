Read the readme for a quick introduction:  
https://github.com/ValorenWoW/sunstrider-core/blob/master/README.md

# FAQ
- How can I contribute as a developer? 
 
Browse the list of [issues](https://github.com/ValorenWoW/sunstrider-core/issues) and tackle any issues you feel able to resolve. Any help in the form of additional information on the issues is also very valuable.
- Why are scripts sources not available?  
Our goals with going open source are multiple:  
    - Allow easier contributions from developers and better visibility to them
    - Prove we are not another bullshitting "worked on secretly for years" server
    - Give back and make most of our work available to the wow emulation community  

We decided to temporarily remove the scripts as an insurance we're the first server launching with our own core. We're still discussing on the exact time we want to release the scripts, but we will do so eventually.

- Why the `#ifdef LICH_KING` defines?  
We are heavily relying on the TrinityCore 3.3.5 branch code for several reasons:
    - Code quality is the best in the private scene
    - The closest we are to TC, the easier we can import their new fixes
    - We have an environment friendly to most wow devs! TBC cores are usually a pain compared to modern Trinitycore.

The #ifdef switches It allows to see what was changed or adapted for BC compared to TrinityCore code, allowing to easily update the code when TrinityCore updates this part of the code again. It also makes the intent of the modification easier to understand.  
Finally, there is a possibility that this core will be made multiversions BC/LK at some point in the future, since a lot of work is already done in that direction.  

# Any other questions? Want to follow the project?
Join our discord at http://discord.valoren.org/