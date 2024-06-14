`<?php

use Illuminate\Console\Command;
use Symfony\Component\Console\Input\InputOption;
use Symfony\Component\Console\Input\InputArgument;
use Illuminate\Support\Collection;
use Carbon\Carbon;

class SimpleReportCommand extends Command {
    protected $name = 'report:simple_report';
    protected $description = 'Creates simple DrivingStatisticsReport for large accounts.';

    protected static $COLUMNS = [
        'DrivingStatistics' => [
            'ESN'                   => null,
            'VIN'                   => null,
            'No. Economico'         => null,
            'Marca'                 => null,
            'Modelo'                => null,
            'Ano'                   => null,
            'Placas'                => null,
            'Fecha'                 => null,
            'kmRecorrido'           => null,
            'VelMaxima'             => null,
            'AccelBrusca'           => null,
            'VueltaBrusca'          => null,
            'FrenadoBrusco'         => null,
            'FrenadoEnSeco'         => null,
            'ExcesoVelocidad (min)' => null,
            'Ralenti (min)'         => null
        ],
    ];

    public function __construct()
	{
		parent::__construct();
	}

    public function fire() {
        $reportType = 'DrivingStatistics';

        $user = User::where('Username', $this->argument('account'))->first();
        $fromDate = Carbon::parse($this->argument('fromDate'), $user->UserTimeZone);
        $toDate = Carbon::parse($this->argument('toDate'), $user->UserTimeZone);

        $fromDate->setTimezone('UTC');
        $toDate->setTimezone('UTC');

        $esns = [

        ];

        // Create file columns
        foreach (static::$COLUMNS[$reportType] as $key => $value) {
            $name = $key;
            $table[] = $name;
        }

        // Creates temp file
        $filepath = storage_path() . "/CFE/$reportType.csv";
        $csv = fopen($filepath, 'w');
        fputcsv($csv, $table);

        foreach ($esns as $esn) {
            $this->info('Processing unit: '. $esn);
            $data = $this->getData($esn, $fromDate, $toDate);
            foreach ($data as $row) {
                $this->info('Processing...');
                fputcsv($csv, (array) $row);
            }
        }

        $this->info('Finished processing...');

        fclose($csv);
        if (filesize($filepath) != 0) {
            // Email report
            $this->info('has content');
        }
    }

    private function getData($esn, $fromDate, $toDate) {
        $sql = "
        Select
            und.ESN                                                             AS 'ESN',
            vh.VIN                                                              AS 'VIN',
            vh.VehicleName                                                      AS 'No. Economico',
            vh.Make                                                             AS 'Marca',
            vh.Model                                                            AS 'Modelo',
            vh.Year                                                             AS 'Ano',
            vh.LicensePlate                                                     AS 'Placas',
            DATE(und.DateTime)                                                  AS 'Fecha',
            Round((MAX(und.Miles) - MIN(und.Miles)) * 1.60934)                  AS 'kmRecorrido',
            Round(MAX(und.Speed) * 1.60934, 0)                                  As 'VelMaxima',
            Sum(IF(und.Reason = 'HARDACCEL', 1, 0))                             AS 'AcelBrusca',
            Sum(IF(und.Reason = 'HARDTURN', 1, 0))                              AS 'VueltaBrusca',
            Sum(IF(und.Reason = 'HARDBRAKE', 1, 0))                             AS 'FrenadoBrusco',
            Sum(IF(und.Reason = 'HARDSTOP', 1, 0))                              AS 'FrenadoEnSeco',
            Sum(IF(und.Reason = 'SPEEDING_END', MinutesAtLoc, 0))               AS 'ExcesoVelocidad (min)',
            Sum(IF(und.Reason = 'IDLING_END', MinutesAtLoc, 0))                 AS 'Ralenti (min)'
        FROM UNIT_DATA.tblUnitData AS und USE INDEX (ESN, DateTime)
        INNER JOIN GPSI.tblVehicles vh ON und.VehicleID = vh.VehicleID
        WHERE und.ESN = '".$esn."'
        AND und.DateTime >= '".$fromDate."'
        AND und.DateTime < '".$toDate."'
        GROUP BY ESN, Fecha
        HAVING kmRecorrido > 0;
        ";

        return DB::connection('UNIT_DATA')->select(DB::raw($sql));
    }

    protected function getArguments() {
        return array(
            array('account', InputArgument::REQUIRED, 'Account to query.'),
            array('fromDate', InputArgument::REQUIRED, 'Report start date.'),
            array('toDate', InputArgument::REQUIRED, 'Report end date.')
        );
    }

}`