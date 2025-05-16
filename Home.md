Welcome to the pflib wiki!

As a true wiki, this is just a dumping ground for notes.

> [!CAUTION]
> Since the code in pflib and our knowledge of the chips is evolving rapidly, please make sure to specify the pflib version you are using as well as any chip-setup that you did (relative to a `HARD_RESET` e.g. parameters you applied).

Make sure to re-configure the build when re-building pflib (unless you are actively developing) so that the version stored in the pflib code aligns with the version of the source code.
```
cd build/
cmake .. && make
```
This will _not_ force re-building of files that would not have otherwise needed to be rebuilt.

## Other Documents
Hosted on FNAL Indico so will need to login to access.
- [CMS HGCROC Tuning Procedure](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259296/TB_QC_Mekhala_UMD_10July2024.pdf)
- [HGCROC3b Datasheet Working Doc](https://ldmx-software.github.io/pflib/HGCROC3b_Working_Document_v1.1.pdf)
- [ECOND Specification Working Document](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259297/ECON-D_specification_working_doc_v1.4_5jan2023.pdf) (_working_ document, feedback about confusing/incorrect points welcome)
- [ECOND Data Formats Working Document](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259298/dataformats_with_econ.pdf) (_working_ document, feedback about confusing/incorrect points welcome)

