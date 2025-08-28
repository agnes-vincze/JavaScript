const getSleepHours = day => {
  switch(day) {
    case 'monday':
      return 8
      break;
    case 'tuesday':
      return 7
      break;
    case 'wednesday':
      return 6
      break;
    case 'thursday':
      return 4
      break;
    case 'friday':
      return 4
      break;
    case 'saturday':
      return 10
      break;
    case 'sunday':
      return 9
      break;
    default:
    return 'Error!'
  }
};

// console.log(getSleepHours('monday'))
// console.log(getSleepHours('friday'))

const getActualSleepHours = () =>
  getSleepHours('monday') + getSleepHours('tuesday') + getSleepHours('wednesday') + getSleepHours('thursday') + getSleepHours('friday') + getSleepHours('saturday') + getSleepHours('sunday');

// console.log(getActualSleepHours())

const getIdealSleepHours = () => {
  const idealHours = 8;
  return idealHours * 7;
}

// console.log(getIdealSleepHours())

const calculateSleepDebt = () => {
  const actualSleepHours = getActualSleepHours()
  const idealSleepHours = getIdealSleepHours()
  if (actualSleepHours === idealSleepHours) {
    console.log('You got the perfect amount of sleep. You got ' + actualSleepHours + ' hours.' )
  } else if (actualSleepHours > idealSleepHours) {
    console.log('You got more sleep than needed. You got ' + (actualSleepHours - idealSleepHours) + ' hours more.')
  } else {
    console.log('You should get some rest. You should get ' + (idealSleepHours - actualSleepHours) + ' hours more.')
  }
}

calculateSleepDebt()
