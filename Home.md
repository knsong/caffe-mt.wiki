Welcome to the caffe-mt wiki!

Features of this version of caffe includes:

**1.MultiTaskDataLayer:**
    
This layer supports parsing label for multi-task training(classification, regression or any of their combination) without the bother of using mutiple DataLayer instead. (Parallel training not suppoerted for this layer till now)

**2.ChannlWiseBNLayer/EltWiseBNLayer**
    
**a.**ChannlWiseBNLayer supports performing Batch Normalization per channel of its input feature maps, which namely will compute a mean/variance/scale/shift for the whole single channel of input feature maps.

**b.**EltWiseBNLayer supports performing Batch Normalization per element of the channel of its input feature maps, which namely will compute a mean/variance/scale/shift for every element of single channel of input feature maps.