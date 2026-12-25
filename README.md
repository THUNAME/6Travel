# 6Travel - A Tool for Large-scale IPv6 Signal-Oriented Measurement

Code for **How IPv6 Extension Headers Behave in the Wild: Filtering, Bypass Surfaces, and Device Fingerprints**.

## Environment

-   Intel(R) Xeon(R) Silver 4314 CPU @ 2.40GHz
-   Ubuntu 20.04.2
-   gcc version 9.4.0
-   libpcap
-   pthread

## Using 6Travel

### Build 6Travel
```bash
cmake -B build .
make -C build
```

Comparable measurements (compare ICMPv6 packets carrying `Destination Options header` with standard ICMPv6 packets)
```
./build/6travel -i eth0 -u icmpv6 -x std,dst targets.txt
```

Known limitation: TCP `ctl<N>` probes add N padding bytes after the upper-layer payload; because a RST/ACK does not report the original payload length and the current decoder does not account for the padding or opt-out URL, such replies may be missed and recorded as timeouts.

## Address Datasets and Measurement Results of this Paper

### Contact E-mail

[jzd25@mails.tsinghua.edu.cn](mailto:jzd25@mails.tsinghua.edu.cn)

### Usage Restrictions

This data is only allowed to be used for academic research. Any form of commercial use, data resale, or other non-academic use is strictly prohibited. Without permission, the data shall not be used to develop commercial products, conduct profit-making analysis, or disseminate it to commercial institutions.

### Acquisition Method

If you need to obtain the data, please send an email to us using your academic institution email. The email subject should indicate: 6Travel Dataset Application for Academic Use - [Applicant's Name] - [Affiliated Institution]. The content of the email should include the following information:

-   Applicant's name, affiliated academic institution, and title/identity (such as graduate student, researcher, etc.).
-   Specific research project name, research purpose, and brief content for which the data is planned to be used.
-   The required data scale, including the quantity, scope and specific types of data needed.
-   A commitment to using the data solely for academic research and not for commercial use or illegal dissemination.

### Review Process

We will review the email within 7 working days after receiving it. After the review is passed, we will send you the data acquisition link and usage authorization instructions via email. If the application is not approved, the specific reason will also be informed.

### Liability Statement

Since these data are sensitive to some of the probed networks, if it is found that the data user violates the agreement of academic use, we have the right to terminate the data usage authorization immediately and reserve the right to pursue legal liability. The data user shall bear all relevant responsibilities arising from the use of the data, and our side shall not be responsible for any problems that may occur during the data usage process.

We are committed to promoting academic cooperation and knowledge progress. Thank you for your understanding and cooperation! If you have any questions, please feel free to contact us.

## License

The source code is released under the [MIT License](LICENSE). Measurement data
is available under the academic-use terms described above.

## Citation

```bibtex
@inproceedings{jia2027how,
    author    = {Jia, Zedong and He, Lin and Gai, Le and Cheng, Daguo and Wei, Chentian and Guo, Kun and Liu, Chenyi and Zhang, Shenglin and Liu, Ying},
    booktitle = {IEEE INFOCOM 2027 - IEEE Conference on Computer Communications},
    title     = {How {IPv6} Extension Headers Behave in the Wild: Filtering, Bypass Surfaces, and Device Fingerprints},
    year      = {2027},
    address   = {Honolulu, HI, USA},
    month     = may # { 24--27,}
}
```
