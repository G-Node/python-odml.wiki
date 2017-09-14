odML (open metadata Markup Language) is an XML based file format, proposed by [Grewe et al. (2011) Front Neuroinform 5:16], in order to provide metadata in an organized, human- and machine-readable way. In this tutorial we will illustrate the conceptual design of odML and show hands-on how you can generate your own odML metadata collection. In addition, we demonstrate the advantages of using odML to screen large numbers of data sets according to selection criteria relevant for subsequent analyses. Well organized metadata management is a key component to guarantee reproducibility of experiments and to track provenance of performed analyses.

What are metadata and why are they needed?
Metadata are data about data. They describe the conditions under which the actual raw-data of an experimental study were acquired. The organization of such metadata and their accessibility may sound like a trivial task, and most laboratories developed their home-made solutions to keep track of their metadata. Most of these solutions, however, break down if data and metadata need to be shared within a collaboration, because implicit knowledge of what is important and how it is organized is often underestimated.

While maintaining the relation to the actual raw-data, odML can help to collect all metadata which are usually distributed over several files and formats, and to store them unitetly which facilitates sharing data and metadata.

Key features of odML
open, XML based language, to collect, store and share metadata
Machine- and human-readable
Interactive odML-Editor
Python-odML library



odML is an initiative to define and establish an open, flexible and easy-to-use format to transport metadata. We started it in the first place to connect our two software projects [RELACS](http://relacs.sourceforge.net/) (by Jan Benda) for acquiring electrophysiological data and the [LabLog](http://lablog.sourceforge.net/) (by Jan Grewe) for project documentation and (meta)data management.

See paper: Grewe J, Wachtler T and Benda J (2011) [A bottom-up approach to data annotation in neurophysiology](http://journal.frontiersin.org/article/10.3389/fninf.2011.00016/full). Front. Neuroinform. 5:16

Metadata is data about data, i.e. it describes the conditions under which the actual raw-data were acquired.

What does that mean? A simple example in the electrophysiological context would be the sample rate with which the acquired data has been recorded. This may sound ridiculous for everyone doing such an experiment should know how the data was acquired. But what if the data has to be shared in a collaboration? At least at this point this little piece of information is essential to make sense out of the shared data, it must not get lost over time. Of course, a complete description about the data includes much more e.g. the stimulus parameters, ambient conditions, etc...

Most of this information is known by the programs used for data acquisition and stimulation. So far, almost any one vendor of acquisition software uses its own format with which such metadata is saved along with the raw-data. Thus there are many different formats around which makes it hard to retrieve the information from files a different tool has written. We hope odML can help to ease this. Here, we describe our approach to this issue.

# Talking about data

The figure illustrates the Food-Chain of science. At its basis (on top) is the lab in which data is recorded, analysed and managed. All the arrows indicate the flow of data and metadata. As said above we need metadata in order to analyse and interpret experimental data. If it comes to sharing of data with collaborators or also with the world (e.g. via public dataservers as [CRCNS](http://crcns.org/) or [G-Node](http://www.g-node.org/) et al.) We need not only to pass the actual data but also lots of information about the applied stimuli, the settings of applied filters etc., i.e. metadata.

DataChain_small.png

# Storing metadata increases the data lifecycle

Unfortunately the knowledge about once acquired data has the tendency to vanish with time. Only well annotated data can be easily reused. Annotation should start as early as possible in the data lifecylce ideally right at the time of recording and should be as far automated as possible.

Datalifecycle_small.png

Anotating data and storing metadata can increase the lifetime of acquired data! Your data deserves it.

For annotation and sharing of data it is necessary to have a format that fulfills certain requirements:
1. Easy to use and ideally human readable.
2. Can be implemented into any recording, analysis or management tool.
3. Open and freely available.
4. Inherently extensible and flexible for science continually changes.
5. More or less unrestricted i.e. it must/should not restrict the user or strictly require entries.
odML aims to meet these requirements whereas, however, at some points some conventions have to be introduced. In our approach we distinctly separate format from content. If you want to know more about the format go to the [data model](http://www.g-node.org/projects/odml/structure). If you want to view the property definitions we suggest visit the [terminologies](http://www.g-node.org/projects/odml/terminologies/odml-terminologies).

# Related initiatives

The issue of sharing data or keeping data publicly available in databases has raised the problem of defining metadata necessary to make sense out of the data. The first initiative in the neuroscience community heading towards this is the so called MINI by the [CARMEN](http://www.carmen.org.uk/) project. We included their "Minimum information about a Neuroscience Investigation" (see their [paper](http://precedings.nature.com/documents/1720/version/1/files/npre20081720-1.pdf)) to be part of our terminologies.