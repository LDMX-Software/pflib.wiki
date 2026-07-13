Welcome to the pflib wiki!

As a true wiki, this is just a dumping ground for notes.

> [!CAUTION]
> Since the code in pflib and our knowledge of the chips is evolving rapidly, please make sure to specify the pflib version you are using as well as any chip-setup that you did (relative to a `HARD_RESET` e.g. parameters you applied).

<details>
<summary>Version Tag Before v3.1.2</summary>
Versions of pflib before v3.1.2 deduced the version at configure time and not at compile time,
so you needed to make sure to re-configure the build whenever you wanted to re-build pflib
so that the version stored in the binaries aligns with the version of the source code.

```
cd build/
cmake .. && make
```

This will _not_ force re-building of files that would not have otherwise needed to be rebuilt.

v3.1.2 pflib resolved this by deducing the version at compile-time, allowing the compiler to
re-build the version target and any downstream binaries if need be.

</details>

## Other Documents
Hosted on FNAL Indico so will need to login to access, ask on #hcal-electronics in the LDMX slack if you do not have FNAL Indico access.
- [pflib C++ Introduction](https://indico.fnal.gov/event/70260/contributions/319544/attachments/189522/261677/EichlersmithT_pflib_2025_07_07.pdf)
- [CMS HGCROC Tuning Procedure](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259296/TB_QC_Mekhala_UMD_10July2024.pdf)
- [CMS HGCAL Commissioning Procedures](https://indico.fnal.gov/event/75151/contributions/344166/attachments/199116/277391/HGCalDPGRunTypes_Jun5.pdf)
- [HGCROC3 Spec v2.0](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/260505/HGCROC3_Spec_Working_Document_v2.0.pdf) (Silicon HGCROC)
- [H2GCROC3 Datasheet 1.2](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259645/H2GCROC3_datasheet_1_2.pdf) (Scintillator HGCROC)
- [ECOND Specification Working Document](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259297/ECON-D_specification_working_doc_v1.4_5jan2023.pdf) (_working_ document, feedback about confusing/incorrect points welcome)
- [ECOND Data Formats Working Document](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259298/dataformats_with_econ.pdf) (_working_ document, feedback about confusing/incorrect points welcome)
- [ECONT Specification Working Document](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/277764/ECON-T_specification_working_doc_v10_1jun2023.pdf)
- [ECON User Manual Website](https://econ-user-manual.docs.cern.ch/) (CERN Internal Website)
- [HcalBackplane ECON Mezzanine Schematic](https://projects-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=8452) (FNAL DocDB)
  - Includes a document detailing additional repairs needed to patch a few design flaws
- [HcalBackplane Schematic](https://projects-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=7785) (FNAL DocDB)
- [Hcal and Ecal lpGBT Mezzanine Schematic](https://projects-docdb.fnal.gov/cgi-bin/private/ShowDocument?docid=8390) (FNAL DocDB)

---

## pflib Dependencies
- Compiler supporting C++20
- CMake
- readline
- yaml-cpp
- nlohmann-json
- Boost (CRC, Python, UnitTest)
- Rogue (optional - for when connecting via a Bittware)

Specifically, pflib is mostly tested in the standardized image Jeremy has shared via Google Drive.

### ZCU Image
Layer | Description
---|---
OS | AlmaLinux 9.4
gcc | 11.4.1
cmake | 3.26.5
readline | 8.1
yaml-cpp | 0.6.3

## Brief History
Versions 1 and 2 were designed with a different board setup where we were connecting to
an intermediate *P*olar*F*ire board (hence the `pf` in the name) that connected to the HGCROC.
This mode was used for a preliminary testbeam and a lot of additional development was done
on top of the basic setup.
We have now switched to a connection where we SSH to a ZCU board which then connects to
the HGCROC directly. This connection has been enabled after branching off of v2.0.6
and is the new `main` branch which has led to a weird branch structure.
```
                 v2.0.6 tag
                 |
--o--o--o--o--o--o--o--o--o--o--o <- `main` branch where releases v3 and above will be
                  \
                   \o--o--o--o--o--o <- `v2` branch with releases >v2.0.6 and <v3
```
We (Jeremy and Tom) have decided to do this so that we can pick and choose which
features that were developed for the testbeam to copy over to the new connection
structure. Some of them rely on the old connection structure and so do not work
with the new structure.

## YAML->Register "Compilation"
The more detailed documentation for this compilation can be found in the pflib/Compile.h file.
The \hgcrocmanual is also a decent reference since that is where most of the parameter names are pulled from.

Translating YAML files containing named settings and their values into actual register values that can be written to the chip requires a (you guessed it) YAML parser.
I have chosen to use [yaml-cpp](https://github.com/jbeder/yaml-cpp) which is very light and easy to install.
v0.6.3 is installed in the ZCU image Jeremy has shared.

**Note**: Make sure to build yaml-cpp with the `YAML_BUILD_SHARED_LIBS=ON` cmake option so that we can link it properly to our code.

An outline of the terminal commands necessary to install yaml-cpp is given below.

```
mkdir yaml-cpp
wget -q -O - \
  https://github.com/jbeder/yaml-cpp/archive/refs/tags/yaml-cpp-0.7.0.tar.gz |\
  tar xz --strip-components=1 --directory yaml-cpp
cd yaml-cpp
cmake -B build -S . -DYAML_BUILD_SHARED_LIBS=ON
cd build
make install
```
