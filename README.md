# Modelling reproducible environment for plant systems biology

The container is based on Urquiza-Garcia U and Millar A. J. 2021 In Silico Plants https://doi.org/10.1093/insilicoplants/diab022

# Running the docker container in windows

docker run -p 8888:8888 -v c:\path_to_\PolyGEN_CCA1_CRISPRa_modelling\scripts\:/model/ -it uurquiza/urquiza2019a_tellurium_sloppycell:latest
