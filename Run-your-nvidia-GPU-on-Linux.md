1. Prérequis : Prévoir la concordance dans l'ordre des versions  
- Tensorflow (le plus restrictif),  
- CuDNN,  
- CUDA-toolkit,  
- Compilateur,  
- nvidia-driver,  
- `gcc`et `g++`,  
puis remonter l'arbre pour l'installation.

![image](uploads/9b240b3cb123fbe495e11f1c875bd2d5/image.png)  
[source](https://www.tensorflow.org/install/source?hl=fr#gpu)  
![image](uploads/5fbeefe362bae0a0296d34a89c0c1fcb/image.png)  
[source](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html)

2. Version de `gcc` et `g++`  
(exemple imposer version 9 au lieu de la dernière version 11 proposée pr défaut)
- installer `build-essential` 
- modifier la version de `gcc` ET `g++` 
[how to](https://www.linuxcapable.com/how-to-install-gcc-compiler-on-ubuntu-linux/)

3. Driver Nvidia  
Bien aller au paragraphe [7](https://doc.ubuntu-fr.org/nvidia) pour désinstaller les versions précédemment installées.  
Puis bien installer le driver via le dépôt ubuntu ou un PPA ! [concordance des versions](https://docs.nvidia.com/deeplearning/cudnn/support-matrix/index.html)  
Si le PC reconnait la carte après l'installation, elle doit apparaitre dans l'outil `nvidia-settings` disponible depuis le terminal bash. 

4. cuda et cuDNN
install cuda-toolkit
install cudNN
suivre [ces instructions](https://gitlab.heverett.com/peatwhee/developpement/-/blob/main/Install_CUDA_and_CUDNN_on_Windows___Linux___by_Techzizou___Geek_Culture___Medium__24_05_2023_15_19_01__1_.html)

5. Tensorflow ET tensorflow-gpu  
Dans l'environnement `conda` ajouter tensorflow ET tensorflow-gpu des versions appropriées.

6. Test jupyter-notebook  
![image](uploads/aca88e6af378b0d60b0bb7ef943fdaf4/image.png)
```
import tensorflow as tf  
physical_devices = tf.config.list_physical_devices()  
print(physical_devices)  
```  