##### Messenger
The messenger thread adds functionality to handle output *logging* and *status emails* when running clusters. 

The traditional way to handle these events in GoLang might be to use the *log* or *fmt* libraries which will allow you
to output information to the terminal in real time. This works for development but at scale when one to many clusters
can be running at the same time, having them all compete to output to the console tends to be messy and confusing. **As
such, this is intended as a solution for logging and tracking clusters in deployment as the *log* or *fmt* libraries
will allow you to see real time outputs from your cluster.**

The **CoreHelper** structure that can also be used to [assist with caching](), also provides functionality to send Log,
Warning, or Fatal messages that will be handled when the cluster is completed.
