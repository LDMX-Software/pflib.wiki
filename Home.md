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
- [CMS HGCROC Tuning Procedure](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259296/TB_QC_Mekhala_UMD_10July2024.pdf)
- [HGCROC3 Spec v2.0](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/260505/HGCROC3_Spec_Working_Document_v2.0.pdf) (Silicon HGCROC)
- [H2GCROC3 Datasheet 1.2](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259645/H2GCROC3_datasheet_1_2.pdf) (Scintillator HGCROC)
- [ECOND Specification Working Document](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259297/ECON-D_specification_working_doc_v1.4_5jan2023.pdf) (_working_ document, feedback about confusing/incorrect points welcome)
- [ECOND Data Formats Working Document](https://indico.fnal.gov/event/69566/contributions/316163/attachments/187982/259298/dataformats_with_econ.pdf) (_working_ document, feedback about confusing/incorrect points welcome)

