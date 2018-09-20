# NAME

VCF::IO - A Perl module for parsing, manipulating and writing VCF files.

# VERSION

Version 0.01

# SYNOPSIS

VCF::IO is used to easily parse, validate, manipulate and write VCF files in
a Perl friendly way. It provides methods for extensive VCF record parsing,
supporting and respecting both small and structural variant VCF specifications
as well as creating, validating and appending new records, or modifying existing
ones. A lot of attention is paid to the validation of VCF header and
meta-information as well as the VCF records themselves. As the VCF format is
very flexible and sometimes the specifications are ambiguous or incomplete, the
validation routines of the module are doing as much validation as possible.
This may cause problems. For example, older versions of the FreeBayes variant
caller output a FORMAT field which does not respect the specs 
(https://github.com/ekg/freebayes/pull/323). For this reason, VCF::IO allows
for multiple validation levels with varying strictness.

There are three validation levels in VCF::IO (and its children modules,
VCF::Header and VCF::Record):

- **basic**: When validation is `'basic'`, only very essential validation
procedures are performed both for header and records, such as requiring that
fields are not missing (e.g. consecutive tabs) and basic content checks (e.g.
that the required attributes do exist in the VCF header and meta-info lines).
- **relaxed**: When validation is `'relaxed'`, additional checks are performed in
both VCF header and records. For example, while when validation is `'basic'`
the chromosome name is not checked for naming consistency according to the 
specs, with `'relaxed'` validation, this check is performed. However, slight
deviations from the specs are allowed (e.g. chromosome may not exist in the
##contig meta-info lines in the case of relaxed record validation, or the 
##contig meta-info lines may not exist at all in the case of the header). The
relaxed validation may prove useful in cases of heavily customized applications
which rely on the basics of the VCF format though.
- **'strict'**: When validation is `'strict'`, VCF::IO performs as many validation
steps as possible in order to comply with each VCF format version specs.

If validation parameter is not provided, the strict validation is performed by
default.

VCF::IO also provides functions that allow the usage of the module in an Object
Oriented or a more script-like manner.

    use VCF::IO;

    # OO usage
    my $vcf = VCF::IO->new({
        'file' => 'my_variants.vcf',
        'validation' => 'relaxed'
    });
    $vcf->parse_and_validate;
    
    # Non-OO usage
    my ($header,$records) = &parse_and_validate_vcf_file($file);

# EXPORT

parse\_vcf\_file
parse\_and\_validate\_vcf\_file
write\_vcf\_file
parse\_vcf\_header
validate\_vcf\_header
parse\_and\_validate\_vcf\_header
parse\_vcf\_sample\_names
write\_vcf\_header
parse\_vcf\_records
validate\_vcf\_records
parse\_and\_validate\_vcf\_records
write\_vcf\_records

## parse\_vcf\_file

Simple non-OO parsing of a VCF file, returning two references: the first is a
hash reference containing the VCF header and meta-info line and the second is
an array reference pointing to an array of hashes with the actual VCF records. 
This function does not perform any essential validations.

    my $file = 'my_variants.vcf';
    my ($header,$records) = &parse_vcf_file($file);

## parse\_and\_validate\_vcf\_file

Simple non-OO parsing and validation of a VCF file, returning the same 
(validated) output as `parse_vcf_file`.

    my $file = 'my_variants.vcf';
    my ($header,$records) = &parse_and_validate_vcf_file($file);

## write\_vcf\_file

Simple non OO writing of a VCF file given a VCF header and some VCF records. 
The first argument must be a VCF::Header object or a valid hash with VCF header 
elements such as the one returned by `VCF::IO::get_header` or 
`VCF::Header-`get\_header>. The second argument must be a VCF::Record object or 
a valid hash with VCF record elements such as the one returned by 
`VCF::IO::get_records` or `VCF::Record-`get\_records>. The third argument must
be a filename to write or a valid filehandle. No validation of the contents is
performed prior to writing! Use other package facilities for this.

    my $file = 'my_variants.vcf';
    my ($header,$records) = &parse_vcf_file($file);
    &write_vcf_file($header,$records,"my_test_out.vcf);

## parse\_vcf\_header

Simple non-OO parsing of a VCF file header and meta-info lines. This function
does not perform any essential validations.

    my $file = 'my_variants.vcf';
    my $header = parse_vcf_header($file);

## validate\_vcf\_header

Simple non-OO validating of a VCF file header and meta-info lines. This function
performs validations according to the supported VCF specifications. It can be 
executed with the result of `parse_vcf_header`.

    my $file = 'my_variants.vcf';
    my $header = parse_vcf_header($file);
    $header = validate_vcf_header($header);

## parse\_and\_validate\_vcf\_header

Simple non-OO parsing and validation of a VCF file header and meta-info lines.

    my $file = 'my_variants.vcf';
    my $header = parse_and_validate_vcf_header($file);

## parse\_vcf\_sample\_names

Simple non-OO parsing of sample names with analyzed variants included in a VCF
file.

    my $file = 'my_variants.vcf';
    my $sample_names = parse_vcf_sample_names($file);

## write\_vcf\_header

Simple non-OO writing of a VCF file header and meta-info lines. The first 
argument must be a VCF::Header object or a valid hash with VCF header elements
such as the one returned by `VCF::IO::get_header` or `VCF::Header-`get\_header>
The second argument must be a filename to write or a valid filehandle. No
validation of the contents is performed prior to writing! Use other package
facilities for this.

    write_vcf_header($header,'output.vcf');

## parse\_vcf\_records

Simple non-OO parsing of a VCF file records and return an array of hashes. This
function does not perform any essential record validations.

    my $file = 'my_variants.vcf';
    my $records = parse_vcf_records($file);

## validate\_vcf\_records

Simple non-OO validating of a VCF file records according to the supported VCF
specifications. It can be executed with the result of `parse_vcf_records`.
A valid VCF::Header object is required.

    my $file = 'my_variants.vcf';
    my $header = parse_and_validate_vcf_header($file);
    my $records = parse_vcf_records($file);
    $records = validate_vcf_records($records,$header);

## parse\_and\_validate\_vcf\_records

Simple non-OO parsing and validation of a VCF file records. A VCF::Header 
object may be provided, otherwise it will be created from the input VCF file.

    my $file = 'my_variants.vcf';
    my $header = parse_and_validate_vcf_header($file);
    my $records = parse_and_validate_vcf_records($file,$header);
    
    # or just
    my $records = parse_and_validate_vcf_records($file);
    

## write\_vcf\_records

Simple non-OO writing of a VCF file records. The first  argument must be a
VCF::Record object or a valid hash with VCF records such as the one returned by
`VCF::IO::get_records` or `VCF::Record-`get\_records>. The second argument
must be a filename to write or a valid filehandle. No validation of the
contents is performed prior to writing! Use other package facilities for this.

    write_vcf_records('output.vcf');

# SUBROUTINES/METHODS

## new

The VCF::IO object constructor. It accepts a set of parameters that are
required to run the asigner and get the output. The parameters can also be a
single file name.

    my $vcf = VCF::IO->new({
        'file' => 'my_variant.vcf',
        'validation' => 'strict'
    });
    
    my $vcf = VCF::IO->new('my_variant.vcf');

## parse

Parses a VCF file without validation regardless of the validation parameter
initialized with.

    my $vcf = VCF::IO->new('my_variant.vcf');
    $vcf->parse;

## validate

Validates a VCF file based on the validation strictness initialized with.
Parsing must have been performed using `parse`.

    my $vcf = VCF::IO->new('my_variant.vcf');
    $vcf->parse;
    $vcf->validate;

## parse\_and\_validate

Parses and validated a VCF file.

    my $vcf = VCF::IO->new('my_variant.vcf');
    $vcf->parse_and_validate;

## write

VCF::IO writing to file. The `output` method must be called first or a
valid filehandle must be provided.

    $vcf->write($fh);

## output

Opens a file for writing the parsed/manipulated VCF contents. Essentially a 
wraper over Perl's `open`.

    $vcf->output('output.vcf');

## done

Closes the file where VCF content is written. Essentially a  wraper over Perl's
`close`.

    $vcf->done;

## has\_header

Returns a true value if the VCF::IO object has a parsed header.

    $vcf->has_header;

## has\_records

Returns a true value if the VCF::IO object has parsed records.

    $vcf->has_records;

## get\_header

Returns a simple hash with the VCF header fields.

    my $header = $vcf->get_header;
    

TODO: Add documentation (the field names)

## get\_records

Returns a simple array of hashes with the VCF record fields. Each hash in the
array represents one VCF record.

    my $records = $vcf->get_records;
    

TODO: Add documentation (the field names)

## get

VCF::IO object getter

    my $param_value = $vcf->get("param_name");

TODO: Validate that the parameter to be got is valid

## set\_header

Sets the header content of the VCF file (a VCF::Header object) either after
parsing or constructed manually.

    # Code example
    

## set\_records

Sets the records content of the VCF file (an array of VCF::Record objects) 
either after parsing or constructed manually.

    # Code example
    

## set

VCF::IO object setter

    $vcf->set("param_name","param_value");
    

TODO: Validate that the parameter to be set is valid

# AUTHOR

Panagiotis Moulos, `<pmoulos at hybridstat.gr>`

# BUGS

Please report any bugs or feature requests using GitHub issues for this package

# SUPPORT

You can find documentation for this module with the perldoc command.

    perldoc VCF::IO

# ACKNOWLEDGEMENTS

People at [HybridStat](http://www.hybridstat.com)

# LICENSE AND COPYRIGHT

Copyright 2018 Panagiotis Moulos.

This program is distributed under the MIT (X11) License:
[http://www.opensource.org/licenses/mit-license.php](http://www.opensource.org/licenses/mit-license.php)

Permission is hereby granted, free of charge, to any person
obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without
restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.
