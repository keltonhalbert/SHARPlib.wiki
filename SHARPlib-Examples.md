# SHARPlib Examples
SHARPlib supplies a number of examples for common use cases or potentially difficult tasks (such as gridded data operations) for both Python and C++. Additionally, the `tests` directory is an excellent place to search for examples of how to do calculate specific parameters or call specific routines. 

## Python Examples
[The Python examples](https://github.com/keltonhalbert/SHARPlib/tree/main/examples/Python) are supplied as Jupyter notebooks, with a `README.md` and `requirements.txt` that can be used to set up an environment with the installed prerequisites. There are two notebooks: One for single profile based computations, using full-resolution (1 Hz sample rate) NWS radiosonde data that demonstrates the parcel lifting API, and another that demonstrates how to work with gridded data with full-resolution HRRR data.
<img width="100%" height="auto" alt="plot-gridded" src="https://github.com/user-attachments/assets/bea5719f-13db-4acb-95cf-2d861e8c6a5d" />
<img width="full" height="auto" alt="parcel-traces" src="https://github.com/user-attachments/assets/bb3072dc-b81e-49cd-a625-3398fa7e7a31" />

## C++ Examples
[The C++ examples](https://github.com/keltonhalbert/SHARPlib/tree/main/examples/C%2B%2B) directory currently contains a singular example, and a minimal script that can be used to compile the example. The example has code that reads profile data from a CSV file into the arrays needed for calculation, and then demonstrates how to perform those calculations. There general process, memory layout, and memory management reflect what is considered best practice.

<img width="full" height="auto" alt="cpp-example" src="https://github.com/user-attachments/assets/a6e003cb-02bb-411b-bc1a-7fefc6e4efb3" />
