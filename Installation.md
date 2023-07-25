
* You can install the precompiled binaries for linux in the <a href="#installation">Installation</a> step
* If you wish to build the binaries yourself, follow <a href="#building-from-source">Building from Source</a>

### Installation
 
| Operating System | Installation | Requirements |
|----------|---------|---------|
| Linux | [Latest Release][latest-release] | [Meshroom Requirements][alicevision-requirements-url] |
| Windows | <a href="#building-from-source">Building from Source</a> | [Meshroom Requirements][alicevision-requirements-url] |

### Building from Source

* Download the project
  ```sh
  git clone https://github.com/mirkosprojects/MeshroomDFM.git
  ```

* Navigate to the project directory
  ```sh
  cd MeshroomDFM
  ```

* Create a new virtual environment with the required packages

  ```sh
  conda env create -f environment.yml
  ```
* Activate the virtual environment

  ```sh
  conda activate MeshroomDFM
  ```

* Execute pyinstaller to build the binaries
  ```sh
  pyinstaller dfm_wrapper.spec      # build the Deep Feature Matching Program
  pyinstaller dfm_analyzer.spec     # build Deep Feature Matching Analyzer
  ```

  > [!NOTE]  
  > Pyinstaller only allows to build binaries for the platform you're running on.
  > If you wish to build the binaries for windows, you have to execute pyinstaller on a windows machine.

* Copy the files to your meshroom directory (Replace  <your_meshroom_folder> with the path to your meshroom folder)

  ```sh
  cp dist/* <your_meshroom_folder>/aliceVision/bin/     # move the binaries to meshroom
  cp DeepFeatureMatching.py DeepFeatureMatchingAnalyzer.py DFMImageTree.py <your_meshroom_folder>/lib/meshroom/nodes/aliceVision/     # move the python nodes to meshroom
  ```

<p align="right"><a href="https://github.com/mirkosprojects/MeshroomDFM/wiki/Usage"><strong>Usage »</strong></a></p>

[latest-release]: https://github.com/mirkosprojects/MeshroomDFM/releases/latest/
[alicevision-requirements-url]: https://meshroom-manual.readthedocs.io/en/bibtex1/install/requirements/requirements.html