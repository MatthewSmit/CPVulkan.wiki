1. The ./CPVulkan/CPVulkan.json file is the "Driver" configuration file, and the library_path variable should point to the built CPVulkan binary file.
1. Set the environmental variable for VK_ICD_FILENAMES to ./CPVulkan/CPVulkan.json.
    * This should currently be set per process, such as `VK_ICD_FILENAMES=/work/CPVulkan/CPVulkan/CPVulkan.json ./cubes` to run a vulkan program called cubes.
    * It can be set per user or globally, but using an actual graphics card will always be much faster.