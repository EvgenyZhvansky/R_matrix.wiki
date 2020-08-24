# 1.	
Download .mat file data examples from here: https://yadi.sk/d/fswyNmd8taKGmw. You could prepare your own .mat file from .mzXML files as described in the [11](https://github.com/EvgenyZhvansky/R_matrix/wiki/Manual#11) section of this manual. You could convert raw MS files to .mzXML files as described in the [12](https://github.com/EvgenyZhvansky/R_matrix/wiki/Manual#12) section of this manual.


# 2.	
Download all files from https://github.com/EvgenyZhvansky/R_matrix/tree/master/mzXMLReader/bin/Release in any directory and run SSM_display.exe file.


# 3.	
Create a cosine similarity spectra matrix with the SSM_display software by selecting .mat file that was created in a previous step by pressing “Open data” button.
![](https://downloader.disk.yandex.ru/preview/98cde9971e09a620f119bf97e6caa04b4b8c84311c3f208ce09bd0c8c908aab9/5f3c1329/yxayIPz3RJdeAEbSfR0OmS1dkrIuOiJycHJpISLi2mP7F1cIylNlWHQdubrGz-4egPSNIziwED3tIu1BnZ1WyA==?uid=0&filename=2020-03-31_10-23-54+%282%29.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)


# 4.	
One could select any pixel on the cosine measure matrix to view the corresponding spectra of that pixel. Also one could select another pixel marked with a circle cursor by pressing arrow keys. 
Titles of figures contain the names of files and the number of a spectrum from this file (after moving median filtration if it was applied). The cosine similarity measure is also reflected above the spectra (in the top-left corner of the right panel with spectra as R=...). The colormap could be changed in Settings by the user choice
![](https://downloader.disk.yandex.ru/preview/b8d7a6842526f221efa039f531f088d3e0a30e59cd473ba0c331e62b516a9a78/5f3c13ac/KyG2rxELqxhDuDzWQqZXmuwtljMSRO1mMb6zkoUstEY_uSt1n02lOVWP2gA_vFpLGaiJAkweBeJpKrF4WAB7Bw==?uid=0&filename=2020-05-19_16-45-55.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)
![](https://downloader.disk.yandex.ru/preview/b0df94353adc35399d0368f676544c04f2bf8e0394016fffbdbe778ab1eaaecc/5f3c141d/62zPuns93x0Pska5Di0PLg-I9o6tsjdOBpXpYSJuV9ejCeVHOEZH8ISL8dmcUkGaBRHnnMxjdEVGDfRH6maXfA==?uid=0&filename=2020-05-19_16-46-43.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)
The upper graph pane reflects the spectrum in the column, and the lower one reflects the spectrum in the row of SSM.


# 5.	
Colormap could be changed in the Settings window. It is possible to apply different colormaps or to present the matrix as a grayscale image.
![](https://downloader.disk.yandex.ru/preview/60a39b7af128ea869628c6780f341e7f59820e12cacedfe150414e3a03a8bab1/5f3c1214/qs0SDJ7NkHiJMFQ32u--8kysbpTbs9gQ1hfJsiML94GZPQHIOMcc7FvsXGA-Z_Qj2882sGp9amgdSAht5efO-Q==?uid=0&filename=2020-05-31_16-19-22.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)
![](https://downloader.disk.yandex.ru/preview/2e8a6b025820fe50dc8f03ce9763d769d83fcee27084d41a5c2154f214e28bb6/5f3c14cf/MMDTgYySuJgGP_S0zlIb7YgQiIoe9DpOVyqh6TKDE5dVWaooULcIstYvDtbt9aBVHQZeKD0U52LaQk0ZJuyDQQ==?uid=0&filename=2020-03-31_10-45-38.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)
![](https://downloader.disk.yandex.ru/preview/543204714441db12f474735f50bdce5b666382b38df6004fed29525128c14e4b/5f3c1504/RicGPaAy7FSFRNWcSmYnG7bQbYgpReBnp6MCnjBejHuVOBuIWV0WCquhF2sPorMExi6V03nWkFreCcNypK3Ntg==?uid=0&filename=2020-03-31_10-47-48.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)
![](https://downloader.disk.yandex.ru/preview/f24de6d3f9184ab75e469659b0dcd689831bfa211ebea347a6df9edcebfdffed/5f3c1547/BEWlZ9yzVILVVazSZvDNqi00tdizZssnnQL1LZqQjPGacnaAcAw5-rIZPVrQJ0Fb3uwHaRGYfnmIeilNxyBaZw==?uid=0&filename=2020-05-31_16-20-33.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)
![](https://downloader.disk.yandex.ru/preview/71deed279ce81ef75f941c5c4ebd7569c8e4a20b3e37ebdd4d277833b3b836a5/5f3c15ab/MWBU7CeIKgFNQKXvJnMFyMGVIiWbmAlGgSlbtQpjAuE9elwa-PRf88WUOW4gi8IohLIu32XEXYMRTx-peLr-7g==?uid=0&filename=2020-03-31_10-48-20.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)
![](https://downloader.disk.yandex.ru/preview/9ee2cf853b48a950bf32f690d9e92e889a6ae141a78f9dd03de090099a6244e5/5f3c157f/QCjCz243a1FrlpAL7up11yICl7nG_NwwjTmmx3kTxfmP7_Tw09MWruPGCd4F0Qjo8obv58y4a1__a58JLkuM8w==?uid=0&filename=2020-05-31_16-21-29.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)


# 6.	
One could zoom in graph pane for one spectrum or both spectra by checking the checkbox “Same X scale”. To unzoom spectra, one could use double-click. While zooming the area one could press the “+” or “-” button to include or exclude the current m/z range from the cosine measure calculation. If the “+” button is clicked before excluding anything, it excludes everything except the active range 
![](https://downloader.disk.yandex.ru/preview/2361c72513eb0b0d922f75ffd50127d84998d4d0036c4f815400e33ba06c227a/5f3c167c/qdLB-vKNOXa29Wos_ilL7hTxEMhibY3sev0dnJw6C086Omz6m_wAMhXDpv5QYPJGKsgreq41wQk9cC8H5F1FkQ==?uid=0&filename=2020-05-19_16-47-16.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)
![](https://downloader.disk.yandex.ru/preview/246a1756f2ac977d249af9e8c73f1e0f0344889956f5069bce1da777bcbc9d34/5f3c16af/IcXojNLhX0RGWtumvw6--Xangppo7f88j3P7NZf8jzykR7kcLRh8wN3oN0ze9-ZUZvlOH3RGaQi88GAhCamoKg==?uid=0&filename=2020-05-31_16-26-18.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)
![](https://downloader.disk.yandex.ru/preview/a8479eca50f1675ded09c4436a4a8fdad9760acbb35a7fddda36f4706c2cf0f5/5f3c16cd/GiizwpjW-1DEFuzkIz5WFAz5YQcwUC6bbDBiT_A-H5N7SkA5P04xFqaQBa6kgrlluh-phjD81eDCcDiM1USPew==?uid=0&filename=2020-05-31_16-28-52.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)

Unzoom after button “+” click (by double-clicking on a graph pane):
![](https://downloader.disk.yandex.ru/preview/c5d32bb43bdd32ebfddec3c870018869b21824a5287b815672e78aa2d94c84aa/5f3c1722/wzGcpw614jC7Tm2a7yBFJeCms6ceBvZsjrLsyMgSVqYntSHgb-fF5RzingbJT-mV5Br0WHIUyaRWeGNVf9pfUg==?uid=0&filename=2020-05-19_16-53-35.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)


# 7.	
By removing the checked ranges of included and excluded m/z ranges from the list-box, one could modify the existing mesh of the m/z array.
![](https://downloader.disk.yandex.ru/preview/a8e9ca7e10f98972bd0f72191a42615998e524dacfe5130aa609c27202db3687/5f3c17dc/AExLOWnSbPLjN6sAWcKfkwPNXeV57FDUodLqSAuasNeHrQGkx7JZHU1dXHhSdK_xxS78Pbk2Dhw7nculKbpejg==?uid=0&filename=2020-05-19_16-54-00.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)

Press “Remove” to delete checked range (so the range is altered from “+” to “-” and vice versa):
![](https://downloader.disk.yandex.ru/preview/525540c863675b4411d7d5ab74033fd3f4171c61c49522ab04b645d33071bc88/5f3c1807/hpVy8aL1Q0IgrqF8irFMoKmIUg8NewxwovUsYSJiAVy1t6SZ9r-9fz0iRPwDOscoaocqwkcOXxt-25kD94pMnw==?uid=0&filename=2020-05-19_16-54-48.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)

Press the “Reset ranges” button to clear all ranges and to calculate the SSM in a whole m/z range.
![](https://downloader.disk.yandex.ru/preview/b6b273a56c8b86376cfd5a52147bdcbcd6e97efba2affd9fa0dcc3cc351de108/5f3c182e/ht5F-cilpgzbdPP0T8Dj1IHjpDNbsoypVbvjHyGAN6emOgAxiu8sVUTUzcATueoQb95wrU_ZgqdaUiscRvzSSA==?uid=0&filename=2020-05-31_16-32-20.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)


# 8.	
Threshold level.
This slider can be used to filter noise intensities from being taken into account. It can take the values between 0% and 10%. 0% percent means that all intensities are taken into account for SSM calculation. 10% means that in each scan, intensity values lower than 10% of their maximum in the scan will be set to zero.
![](https://downloader.disk.yandex.ru/preview/06d710eb427549486c404c7c58dce48785b86732e5276954a75c808eacca2258/5f3c187e/IcExxsdq2wWEigFzYSlGePYve6rtW2k2QF8OsBxZFHPPDqz2duAbcykZLfZCjNtNPyB1UOVSgkwB9583VEM7aA==?uid=0&filename=2020-05-19_16-56-00.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)
 

# 9.	
Outliers level.
Outliers slider allows excluding those pixels (columns and rows), whose sum of values is less than the value of the outliers level. Outliers level could be varied to exclude those spectra (both rows and columns of these spectra) from consideration, whose sum of similarity values to other spectra is less than the selected percent of range of this sum for all spectra. Outliers level varies from 0%, when all of the scans will be considered, to 100%, which means that only one scan will be left (of course, that doesn’t make sense, but values under 100% could be considered).
![](https://downloader.disk.yandex.ru/preview/651ea3666b4a98499e42350f7995ea976003b11003e6c7a6fbc54b3c3f6a18b9/5f3c18a3/JL-oP5mX9mWSK327gXPd967p-igtTNY94whtzqMk4jtPz5EdeGdjm2IjDWiODE90EYJYG4Kj_uWW8CLPrGYbiA==?uid=0&filename=2020-05-19_16-57-25.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048) 
The range of outlier levels is 0 - 100%. 0 corresponds to the minimum of the sum of R values in columns (or rows as they are equal), and 100 corresponds to the maximum.


# 10.	
“Save” button allows saving the cosine measure matrix view as a .png, .jpg, .bmp, or .gif file or both SSM view and two spectra, or stream the cosine measure matrix and other data in .txt file. Also one could call the context menu by clicking the right mouse button on the graph panes with spectra.
There are four options to save the results: 1) saving figures of both spectra similarity matrix and two spectra corresponding to a selected pixel in an automated way by “Save images”; 2) saving figures of the spectra similarity matrix with choosing name and extension of the file by “Save image as…”; 3) save two spectra in .emf vector format through the context menu of the graph pane; 4) saving data in a text file in automated mode by “Save data”. Data is tab-separated in the last option and includes coordinates of clicked pixel, filenames of the corresponding measurements and scans, mass spectra of selected pixels (both included and excluded from calculations separately), m/z array and SSM.
![](https://downloader.disk.yandex.ru/preview/51d66921adcbda8537b138c50d337bd07e32bf3db480802af9606326fb8455ca/5f3c18c8/GJIHQ2NujPRPL30ZPscpwxNgsOilMKzeFuZ_maJd7YYWQRVIK4bwZKfj7-cd0n7gJsFt_nbm49_WhpG8_daT9w==?uid=0&filename=2020-05-19_16-57-51.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048)


# 11.
Convert one or multiple mzXML files (should be prepared with options described in 12 section)  to .mat format via executable file mzXML2mat.exe (https://yadi.sk/d/sGVGPpEjst9Ujw). Requires 1GB of free space in the system partition. First, select the desired mzXML files in the open file dialog, then follow the instructions in the command window and wait until the process is finished. It will create a “data.mat” file in the same directory, where mzXML files were taken from. The file could be renamed in the future by the user. The parameters are listed below. Conversion will be processed after setting the parameters. Wait for the "Press any key to exit... " message.
![](https://downloader.disk.yandex.ru/preview/8d7ed6cf2c7452b92ea49f0257d7a0a35f1bd759af38c54268f4ad967c01106e/5f3c1911/L1nzrgyrvDKIf7UHMIjbo5iluhQz2YixoL2hMSFQ--yC-Pp_UfDattXVrRqis1P9poGKukgRWPbUKimNKavt3A==?uid=0&filename=2020-08-14_19-06-47.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048) 
It will create a “data.mat” file in the same directory, where mzXML files were taken from. The file could be renamed in the future by the user. The parameters are listed below. Conversion will be processed after setting the parameters. Wait for the "Press any key to exit... " message.

m/z min: float, optional
 
Lowest m/z cutoff: Mz lower than m/z min would not be converted and processed. The default value is 200. Acceptable values m/z > 0.

m/z max: float, optional
 
Highest m/z cutoff: Mz higher than m/z max would not be converted and processed. The default value is 1000. Acceptable values m/z > m/z min.

m/z bin: float, optional
 
The bin width of m/z array: a step of m/z array, which will be used for binning spectra to the vector in space from m/z min to m/z max with step m/z bin. The default value is 0.1. Acceptable values m/z < (m/z max - m/z min).

median width: int, optional
 
The number of scans to be averaged with a moving median filter (https://doi.org/10.1038/s41598-018-37560-0). Moving median filter width and step are equal to the median width. The default value is None. If the value is None then median width is recalculated in a way to binned median spectra not to exceed allowed space in RAM. Acceptable values from 0 to the minimum number of scans in measurements.

GB_max: int, optional
 
The allowed maximum of RAM space (in GB) to be allocated for scans stored in measurements. The default value is 2. Acceptable values from 1 to the actual free RAM space.

Notes:
 
If median width is specified, the number of scans to be taken into account from each measurement will be calculated due to RAM limits. So, only the first scans from each mzXML file will be processed for the RAM limit to be not exceeded. For example, if each scan in any measurement would be 1GB size, n_median=1, and each measurement consists of 10 scans (total 2 measurements), then only the first scan of each measurement will be placed in the output dataset due to the 2GB RAM limit. Whereas skipping n_median (n_median=None) would lead to automated n_median calculation, which means n_median would be set to 10 in this example.
The total number of scans in output (N) affects the time or even the possibility of the SSM_display to make calculations. Higher N will lead to the size of the calculated SSM as N2. Thus, the user should control the N for not to exceed RAM in the SSM_display process.

The python script mzXML2mat.py could be used otherwise for the same purposes in the same way. The script is developed in Python3.5.2 with packages described in Requirements.txt.
The most important function here is read_and_convert_data(filenames, mzmin=200, mzmax=1000, mz_bin=0.1, n_median=None, GB_max=2), which performs calculating m/z array for binned spectra; binned spectra; median filtering of binned spectra.

Parameters:
 
filenames: list 

A list of mzXML files.

mzmin: float, optional
 
Lowest m/z cutoff: Mz lower than mzmin would not be converted and processed. The default value is 200. Acceptable values m/z > 0.

mzmax: float, optional
 
Highest m/z cutoff: Mz higher than mzmax would not be converted and processed. The default value is 1000. Acceptable values m/z > mzmin.
 
mz_bin: float, optional
 
The bin width of the m/z array: a step of the m/z array, which will be used for binning spectra to the vector in space from mzmin to mzmax with step mz_bin. The default value is 0.1. Acceptable values m/z <(mzmax - mzmin).
 
 
n_median: int, optional
 
The number of scans to be averaged with a moving median filter (https://doi.org/10.1038/s41598-018-37560-0). Moving median filter width and step are equal to the n_median. The default value is None. If the value is None then n_median is recalculated in a way to binned median spectra not to exceed allowed space in RAM. Acceptable values from 0 to the minimum number of scans in measurements.

GB_max: int, optional
 
The allowed maximum of RAM space (in GB) to be allocated for scans storing in measurements. The default value is 2GB. Acceptable values from 1 to the actual free RAM space.
 
 
Returns:

mz_array, binned_spectra, scans_count: tuple

mz_array: m/z bin values.

binned_spectra: ndarray of shape [total_number_of_scans, number_of_bins], which corresponds to binned spectra in mz_array.

scan_count: ndarray of shape [number_of_files], each number in the array corresponds to the number of scans in each file.


Notes:
If n_median is specified, the number of scans to be taken into account from each measurement will be calculated due to RAM limits. So, only the first scans from each mzXML file will be processed for the RAM limit to be not exceeded. For example, if each scan in any measurement would be 1GB size, n_median=1, and each measurement consists of 10 scans (total 2 measurements), then only the first scan of each measurement will be placed in the output dataset due to the 2GB RAM limit. Whereas skipping n_median (n_median=None) would lead to automated n_median calculation, which means n_median would be set to 10 in this example.
The total number of scans in output (N) affects the time or even the possibility of the SSM_display to make calculations. Higher N will lead to the size of calculated SSM as N2. Thus, the user should control the N for not to exceed RAM in the SSM_display process.


# 12.	
Convert any mass spectra files to files in mzXML format via MsConvertGUI from the ProteoWizard project, which is available from here:
http://proteowizard.sourceforge.net/download.html
It requires Microsoft.NET 4.7.2 Framework to be installed.
The program should be used for raw (MS1 level) files to be converted with the parameters that are indicated in the screenshot below:
![](https://downloader.disk.yandex.ru/preview/450f27457dd2a22476d3362213fc20c29b1a981d337aace38e8401a13790f878/5f3c194e/Icf75W0I48nW3sg6nWjUYx67RKAmUn15w_QdwFJ2Jiiw2zS1Xr4_zTM89MroOlPWIp4UuPUte4WOyH_AOe7ZKg==?uid=0&filename=2020-03-30_13-19-12.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&owner_uid=99613579&size=2048x2048) 
The parameters could vary due to the version of the MSConverterGUI. The most important parameters to be set are in the Options block.

