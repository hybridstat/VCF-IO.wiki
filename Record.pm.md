# NAME

VCF::Record - The great new VCF::Record!

# VERSION

Version 0.01

# SYNOPSIS

VCF::Record provides methods for parsing, validating, manipulating and writing
VCF file records and meta-information lines based on the VCF file 
specifications. A VCF::Record object can be initialized by providing a VCF file
as a single input, or by providing a hash with parameters with the following 
posssible keys: `file`, `data`, `validation`.

`file` is a valid, existing VCF file, `data` is a hash with header data. To
see an example, just parse a VCF file and inspect the has returned by the
function `get_header`. If both `file` and `data` are provided, `file` will
be used. `validation` sets the header validation strictness.

Usage:

    use VCF::Header;
    use VCF::Record;

    # Parse from file
    my $record = VCF::Record->new($file);
    
    # Simple parsing
    $record->parse; 
    
    # Parsing and strict validation - requires VCF::Header
    $header->parse_and_validate->get_header;
    $record->parse_and_validate($header); 
    
    # Parse from data
    my $rdata = $record->get_records;
    my $new_record = VCF::Record->new({
        'data' => $rdata,
        'validation' => "relaxed"
    });

# SUBROUTINES/METHODS

## new

The VCF::Record object constructor. It accepts an existing VCF file.

    my $record = VCF::Record->new({
        'file' => 'my_variant.vcf'
    });
    my $record = VCF::Record->new('my_variant.vcf');

## parse\_all

VCF::Record object simple OO parsing of all records in a VCF file. This method 
does not perform any essential validations on record corectness.

    $record->parse_all;

## validate\_all

VCF::Record object validation of a VCF file records. This method performs 
record field validations according to each supported file format
specifications and according to validation level. It can be used when
parsing and validating at separate stages, e.g. when a record must be added to
the file. A VCF::Header object is required for validation.

    $record->validate_all;

## parse\_and\_validate\_all

VCF::Record object parsing and validation of a VCF file records. This method
method performs record validations according to each supported file format
specifications and according to validation level. A VCF::Header object is 
required for validation.

    $header->parse_and_validate($header);

## parse\_one

Create a hash with VCF data for a single record by parsing a VCF record line. 
This method does not perform any essential validations on record corectness.

    $record->parse_one;

## validate\_one

Validate a hash with VCF data for a single record parsed by `parse_record`. In
order to perform validation, a VCF::Header object must be also provided. It can
be the VCF::Header object or the result of `VCF::Header::get_header`. It's
better to provide the VCF::Header object, as it's usually validated whille in 
the other case, validation will be reperformed according to validation level. 

    $record->validate_one($fields,$header);

## parse\_and\_validate\_one

Create a hash with VCF data for a single record by parsing a VCF record line,
while validating on record corectness according to the validation level
declared on VCF::Record object initialization. In order to perform validation,
a VCF::Header object must be also provided. It can be the VCF::Header object 
or the result of `VCF::Header::get_header`. It's better to provide the 
VCF::Header object, as it's usually validated whille in  the other case, 
validation will be reperformed according to validation level.

    $record->parse_and_validate_one($line,$header);

## add\_key\_value\_attr

Adds a new key-value attribute to a record in fields that allow this, that is
the INFO and SAMPLE (FORMAT). The key must have been added to the
VCF header first (using the VCF::Header::add method), otherwise the validation
will fail.

We remind that the SAMPLE attribute is a helper VCF::Record attribute for
storing each VCF samples' genotypes and other data.

    my $rec = $record->get_records->[0];
    my %kv = (
        MYANN => ["A|geneA|dis1^dis2^dis3|phen1^phen2^phen3"],
        MYSCORE => 0.458
    );
    $record->add_key_value_attr(\%kv,"INFO",$header,$rec);

## add\_key\_attr

Adds a new key attribute to a record in fields that allow this, that is the ALT
FILTER and FORMAT attributes. The key must have been added to the VCF header
first (using the VCF::Header::add method), otherwise the validation
will fail.

    my $rec = $record->get_records->[0];
    my @f1 = ("q10","p30");
    $record->add_key_attr(\@f1,"FILTER",$header,$rec);

## add

Validates a new record and adds it to the VCF records object. The argument is
a hash with the record information to be added. The record will be validated
according to the validation strictness initialized with the VCF::Record object
and then added to the collection

    $record->add($r);
    

TODO: Proper example

## change

Change the attributes of a given record. This function will **not** add new keys
and values to an existing record. Use the `add_key_attr` and 
`add_key_value_attr` methods for this.

The `change` method must generally be used with much caution.

**This method is pending implementation**

## lookup

A very simple lookup method to retrieve a record based on a simple internal id
consisting of _CHROM_\__POS_\__REF_\__ALT_. If _ALT_ is multi-allelic, the
different alleles are joind by comma (,). Thus, the _ALT_ to be looked up
must be an array reference (see example below).

Currently **ALL** the fields of $search must be specified.

    my $search = {
        'chrom' => "1",
        'pos' => 123456,
        'ref' => "A",
        'alt' => \["G"\]
    }
    $record->lookup($search);

TODO: A more sophisticated find method looking with additional criteria, like
      a filter value, a range of coordinates etc. The input VCF will have to be
      sorted.

## output

Opens a file for writing the parsed/manipulated VCF records. Essentially a 
wrapper over Perl's `open`. The second argument determines the writing mode, 
which is one of `'new'` (default) or `'append'`.

    $record->output('records.vcf');

## write

VCF::Record writing to file. The `output` method must be called first or a
valid filehandle must be provided.

    $record->write;

## done

Closes the file where VCF records are written. Essentially a  wraper over Perl's
`close`.

    $record->done;

## length

Returns the number of VCF records.

    my $size = $record->length;
    

## has\_records

Check if a VCF::Record object has any records recorded. It will return a falsey
value if nothing has been parsed yet.

    my $has = $record->has_records;
    

## get\_records

Returns a simple array of hashes with the VCF records and their fields.

    my $records = $record->get_records;
    

TODO: Add documentation (the field names)

## get\_record

Returns a hash with the $i-th VCF record, where $i can be a record we know or
the result of the `find` method.

    my $rec = $record->get_record($i);
    

## get

VCF::Header object getter

    my $param_value = $header->get("param_name");
    

## set\_record

Replaces the $i-th record with the given record hash. Requires a VCF::Header 
object or the result of VCF::Header::get\_header.

    $record->set_record($i,$rec,$header);
    

## set\_records

Sets the actual parsed records content of the VCF file (an array of hashes)
either after parsing or constructed manually.

    my $file = 'my_variants.vcf';
    my $my_records = &parse_vcf_records($file);
    $record->set_records($my_records);
    

## set

VCF::Header object setter

    $header->set("param_name","param_value");
    

# AUTHOR

Panagiotis Moulos, `<pmoulos at hybridstat.gr>`

# BUGS

Please report any bugs or feature requests to GitHub package issues.

# SUPPORT

You can find documentation for this module with the perldoc command.

    perldoc VCF::Record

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
