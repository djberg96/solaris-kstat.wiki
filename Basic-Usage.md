    require 'solaris/kstat'
    require 'pp'
    include Solaris

    k = Kstat.new('cpu_info', 0, 'cpu_info0')
    pp k.record

    {'cpu_info'=>
      {0=>
        {'cpu_info0'=>
          {'chip_id'=>0,
           'fpu_type'=>'sparcv9',
           'device_ID'=>0,
           'cpu_type'=>'sparcv9',
           'implementation'=>'Unknown',
           'clock_MHz'=>502,
           'state_begin'=>1105974702,
           'state'=>'on-line'}
        }
      }
    }
