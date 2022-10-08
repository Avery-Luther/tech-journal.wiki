### Storage Methods
* Contiguous allocation is when the file size is determined at the time of creation. That size can never be exceeded 
* Linked list allocation is when there is a set block size, then when a file is created there is a file header that points to the first block. Each block contains part of the data and points to the next block. The last block indicates the end of the file.
* Segment-based allocation starts with a file header. The header points to a table that indicates where different blocks of data are stored on a disk. This allows for the data to be split up on the disk.
* Indexed file location is when the user specifies a maximum file size then the system makes a corresponding amount of block indexes stored with the file header. The block indexes point to blocks in different parts of the disk. 
* Multilevel indexed allocation is like regularly indexed allocation but with indirect block indexes. Single indirect blocks include another index before the data. Double includes 2 and triple use 3 layers. This allows for massive flies with tiny headers.
* Inverted allocation is like linked list allocation except when a file is modified it uses the same data blocks over again and only writes new data in spots where data was changed. This can save a lot of space on disk.

### Secondary Storage Management
* Secondary storage is used to store data permanently because main memory is volatile (data doesn’t persist through power loss)and small.
* Disks come in multi-platter packs. Each platter has many tracks and each track has many sectors.
* A cylinder is a set of tracks that are on separate platters but are in the same position. 
* The main performance numbers for a disk are access time and bandwidth 
* On a hard drive the steps needed to retrieve data are moving the read/write heads to the right track and surface(seek time), then they wait for the right sector to be in position(latency), then they can read.
* Transfer time is the time that it takes for data to transfer between the disk and main memory.
* A free space list shows what space is free on a disk.
* There are many methods of disk scheduling. Some are first come first serve, shortest seek time first, SCAN scheduling is when the disk arm moves from one side of the platter to the other reading and writing data in the spots requested when the arm is over that spot, Circular scan is the same thing as regular SCAN but it goes back to the start of the disk without doing anything on the return trip, and circular look is when the arm only goes as far as the last request then reverses.

###Chapter 6
* Storage in “the cloud” is storage devices that are on the internet. Some are google drive and dropbox 
* Although I use a lot of cloud storage for my school work I much prefer to use local storage. It is much faster than cloud solutions and I know who has access
* External hard drives are connected to computers with interfaces like USB, FireWire, and eSATA.
* Most hard drives can come in one of two physical sizes, 5.25-inch drives which are used in servers and desktops, and 2.5-inch drives which can be found in laptops or be used by SSDs.
* You can also put hard drives in external bays.
* SSDs use nonvolatile flash memory instead of spinning platters.
* They use no moving parts, are much smaller and faster, but don’t last as long as hard drives.
* SSDs are also very expensive.
* There are some disks that use both spinning platters and SSD technologies. 
* The two major hard drive interfaces are IDE or ATA and SCSI 
* IDE is more for home and office systems whereas SCSI is used for servers
* Today the main connectors used for hard drives are SATA or IDE/ATA drives, and SAS for SCSI drives
* A cluster is the smallest amount of space used for one file
* A sector is the smallest data size on a drive. They are normally 512 bytes.
* One corresponding track on all of the platters is a cylinder
* A redundant array of independent disks (RAID) are used for keeping data redundant to prevent data loss.
* RAID can be implemented through software or hardware
* Different levels of RAID can be used at different levels. Some levels are RAID0 which stripes the data between 2 or more dives and offers no fault tolerance, RAID 1 is when the data is mirrored between 2 or more drives and provides the highest possible fault tolerance, RAID 5 is when the data is split up between 3 or more drives and stores parity data that allows the array to reconstruct data from a failed drive.
* Most RAID levels can be used simultaneously for more redundancy or speed.
* I have used RAID in the past to make multiple physical drives into one logical drive with RAID 0. It makes the configuration of a system much easier when you do.
