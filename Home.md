Welcome to the ESXimager wiki!

# About
This tool creates digital forensics images of files from a VMware ESXi server. Images are created with dd, MD5 and SHA1 hashes are calculated, and then the images is transferred from an ESXi server to an imaging machine via SFTP. 

Written and Perl and utilizes Tk. 

![Basic ESXimager GUI](http://i.imgur.com/pFwpiMf.png)

# Usage
    esximager.pl

# Before Creating an Image 
## Required Perl Modules
    use Tk;  (v804.028_503)
    use Tk::ProgressBar;  (v4.014)
    use Tk::MsgBox;  (v4.002)
    use Tk::DirTree;  (v4.021)
    use Tk::Pane;  (v4.007)
    use Tk::Font;  (v4.004)
    use Net::OpenSSH;  (v0.62)
    use Net::SFTP::Foreign;  (v1.77)
    use Data::Dumper;  (v2.124)
    use Time::HiRes;  (v1.9726)

This code was tested working on Perl v5.10.1

## Enable SSH on ESXi 
This tool connects and executed commands on the ESXi server via SSH which is disabled by default. 
[How to enable SSH on ESXI](http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2004746)

# How-To
## Create an Image
## Manually Verify Image Integrity
## View File Information