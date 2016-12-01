Welcome to the String-to-Binary-Data


package java_eg;

import java.io.UnsupportedEncodingException;

/**
 *
 * @author shchandran
 */
public class Java_eg {

    /**
     * @param args the command line arguments
     * @throws java.io.UnsupportedEncodingException
     */
    public static void main(String[] args) throws UnsupportedEncodingException {
        // TODO code application logic here

        String InitialString = "ZGRkZHJmZHRyZGRmdA==";
        String mainStr = "";
        String outPut = "";
        int modeval = 0;
        byte[] bytes = InitialString.getBytes("US-ASCII");

        int size = bytes.length;
        for (int i = 0; i < size; i++) {
            String tobyteString = "";
            int byteReader = bytes[i];
            while (byteReader > 0) {
                if (byteReader % 2 == 0) {
                    tobyteString += '0';
                } else {
                    tobyteString += '1';
                }
                byteReader = byteReader / 2;

            }
            String temStr = "";

            if (tobyteString.length() <= 8) {
                int ln = tobyteString.length();
                int lesval = 8 - ln;
                tobyteString = reverse(tobyteString);

                for (int j = 0; j < lesval; j++) {
                    temStr += '0';
                }
                temStr = temStr + tobyteString;

            }

            mainStr += temStr;

        }
        int lems = mainStr.length();
        if (lems % 6 != 0) {
            modeval = lems % 6;

            modeval = 6 - modeval;

            for (int i = 0; i < modeval; i++) {
                mainStr += '0';
            }
        }
        //  System.out.println("the merged val is" + mainStr);
        String datstr = "";
        char[] charArray = mainStr.toCharArray();
        int k = 0;
        String[] Strrarr=  new String[10000];
        int[] intArray = new int[6];
        String tmp = "";
        for (int i = 0; i < mainStr.length(); i += 6) {

            for (int j = i; j < i + 6; j++) {

                char sd = charArray[j];
                datstr += sd;
                if ((j + 1) % 6 == 0) {
                    //    System.out.println("length os shajin" + datstr);
                    Strrarr[k] = datstr;
                    k++;

                }

            }

            tmp = datstr;
            datstr = "";

            //          
            char[] starr = tmp.toCharArray();
            //  System.out.println("length " + starr.length);
            int finalval = 0;
            int increment = 0;
            for (int m = 5; m >= 0; m--) {
                //

                intArray[m] = Integer.parseInt(String.valueOf(starr[m]));
                int def = intArray[m];
                finalval += def * Math.pow(2, increment);
                increment++;
            }

            //  System.out.println("final vsvs " + finalval);
            char strTempo;
            if (finalval <= 25) {
                strTempo = (char) (65 + finalval);
            } else if (finalval >= 26 && finalval <= 51) {
                strTempo = (char) (71 + finalval);
            } else {
                strTempo = (char) (finalval - 4);
            }

            //124
            outPut += strTempo;
            //   System.out.println("the val at end is " + (char) (65 + finalval));

        }
        if (modeval == 2) {
            outPut += "=";
        } else if (modeval == 4) {
            outPut += "==";
        }
        System.out.println("final value is " + outPut);

    }

    public static String reverse(String input) {
        char[] in = input.toCharArray();
        int begin = 0;
        int end = in.length - 1;
        char temp;
        while (end > begin) {
            temp = in[begin];
            in[begin] = in[end];
            in[end] = temp;
            end--;
            begin++;
        }
        return new String(in);
    }

}
