Install Isaac Sim using its source code

apt install -y gcc-11 g++-11

to set gcc to 11
```
update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 110 \
&& update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 110 \
&& update-alternatives --set gcc /usr/bin/gcc-11 \
&& update-alternatives --set g++ /usr/bin/g++-11 \
&& gcc --version
```

Omniverse Kit cannot be run as the root user without the --allow-root flag or envvar OMNI_KIT_ALLOW_ROOT set to 1.
You can bypass the restriction:
```
${ISAACSIM_PATH}/isaac-sim.sh --allow-root
```
Or set the environment variable:
```
export OMNI_KIT_ALLOW_ROOT=1  
${ISAACSIM_PATH}/isaac-sim.sh
```



workstation installation is recommended if you want to run Isaac Sim as a GUI application on Windows or Linux with a GPU [docs](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/install_workstation.html) 
